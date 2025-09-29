# java.html.4.3
// server.js
const express = require("express");
const app = express();
const PORT = process.env.PORT || 3000;
app.use(express.json());

/**
 * Keyed async mutex for concurrency control
 * Ensures only one request modifies a seat at a time
 */
class KeyedMutex {
  constructor() {
    this.tails = new Map();
  }

  async lock(key) {
    const prev = this.tails.get(key) || Promise.resolve();
    let release;
    const next = new Promise(res => { release = res; });
    this.tails.set(key, prev.then(() => next));
    await prev;
    return () => {
      release();
      if (this.tails.get(key) === next) this.tails.delete(key);
    };
  }
}

const mutex = new KeyedMutex();

/**
 * Seat data (in-memory store)
 * Each seat has: state, heldBy, holdExpiresAt, holdTimer
 */
const seats = new Map();
for (let i = 1; i <= 10; i++) {
  seats.set(String(i), {
    state: "available",   // available | held | booked
    heldBy: null,
    holdExpiresAt: null,
    holdTimer: null
  });
}

function clearHoldTimer(seat) {
  if (seat.holdTimer) {
    clearTimeout(seat.holdTimer);
    seat.holdTimer = null;
    seat.holdExpiresAt = null;
  }
}

/** GET all seats */
app.get("/seats", (req, res) => {
  const result = {};
  for (const [id, seat] of seats) {
    result[id] = {
      state: seat.state,
      heldBy: seat.heldBy,
      holdExpiresAt: seat.holdExpiresAt
    };
  }
  res.json(result);
});

/** POST hold a seat */
app.post("/hold", async (req, res) => {
  const { seatId, userId, holdSeconds = 30 } = req.body;
  if (!seatId || !userId)
    return res.status(400).json({ message: "seatId and userId required" });

  const seat = seats.get(String(seatId));
  if (!seat) return res.status(404).json({ message: "Seat not found" });

  const unlock = await mutex.lock(seatId);
  try {
    if (seat.state === "booked") {
      return res.status(409).json({ message: "Seat already booked" });
    }
    if (seat.state === "held") {
      return res.status(409).json({ message: `Seat is held by ${seat.heldBy}` });
    }

    seat.state = "held";
    seat.heldBy = userId;
    seat.holdExpiresAt = Date.now() + holdSeconds * 1000;

    clearHoldTimer(seat);
    seat.holdTimer = setTimeout(async () => {
      const unlockTimer = await mutex.lock(seatId);
      try {
        if (seat.state === "held" && seat.heldBy === userId) {
          seat.state = "available";
          seat.heldBy = null;
          seat.holdExpiresAt = null;
          seat.holdTimer = null;
        }
      } finally {
        unlockTimer();
      }
    }, holdSeconds * 1000);

    res.json({ message: "Seat held", seatId, heldBy: userId, holdExpiresAt: seat.holdExpiresAt });
  } finally {
    unlock();
  }
});

/** POST confirm a held seat */
app.post("/confirm", async (req, res) => {
  const { seatId, userId } = req.body;
  if (!seatId || !userId)
    return res.status(400).json({ message: "seatId and userId required" });

  const seat = seats.get(String(seatId));
  if (!seat) return res.status(404).json({ message: "Seat not found" });

  const unlock = await mutex.lock(seatId);
  try {
    if (seat.state === "booked") return res.status(409).json({ message: "Seat already booked" });
    if (seat.state !== "held" || seat.heldBy !== userId) {
      return res.status(409).json({ message: "Seat is not held by you" });
    }

    seat.state = "booked";
    seat.heldBy = userId;
    clearHoldTimer(seat);

    res.json({ message: "Seat booked", seatId, bookedBy: userId });
  } finally {
    unlock();
  }
});

/** POST cancel a seat */
app.post("/cancel", async (req, res) => {
  const { seatId, userId } = req.body;
  if (!seatId || !userId)
    return res.status(400).json({ message: "seatId and userId required" });

  const seat = seats.get(String(seatId));
  if (!seat) return res.status(404).json({ message: "Seat not found" });

  const unlock = await mutex.lock(seatId);
  try {
    if (seat.heldBy !== userId && seat.state !== "booked") {
      return res.status(403).json({ message: "You don't hold or own this seat" });
    }

    seat.state = "available";
    seat.heldBy = null;
    clearHoldTimer(seat);

    res.json({ message: "Seat released", seatId });
  } finally {
    unlock();
  }
});

/** POST book-now (atomic booking without hold) */
app.post("/book-now", async (req, res) => {
  const { seatId, userId } = req.body;
  if (!seatId || !userId)
    return res.status(400).json({ message: "seatId and userId required" });

  const seat = seats.get(String(seatId));
  if (!seat) return res.status(404).json({ message: "Seat not found" });

  const unlock = await mutex.lock(seatId);
  try {
    if (seat.state === "available") {
      seat.state = "booked";
      seat.heldBy = userId;
      clearHoldTimer(seat);
      return res.json({ message: "Seat booked", seatId, bookedBy: userId });
    } else {
      return res.status(409).json({ message: `Cannot book: seat is ${seat.state}` });
    }
  } finally {
    unlock();
  }
});

// Start server
app.listen(PORT, () => {
  console.log(`Ticket booking server running on http://localhost:${PORT}`);
});
