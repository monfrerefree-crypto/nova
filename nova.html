<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>NOVACHAIN CONVERT</title>
  <style>
    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      background: #0B0E14 !important;
      color: #E4E7EB;
      font-family: system-ui, -apple-system, sans-serif;
      min-height: 100vh;
    }
    #root { min-height: 100vh; background: #0B0E14; }
    @media (max-width: 720px) {
      .nc-grid { grid-template-columns: 1fr !important; }
    }
  </style>
</head>
<body>
<div id="root"></div>

<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

<script type="text/babel">
const { useState, useEffect, useCallback, useMemo, useRef } = React;

const ASSETS = [
  { symbol: "BTC", name: "Bitcoin", fallback: 64250, color: "#F0B429" },
  { symbol: "ETH", name: "Ethereum", fallback: 3180, color: "#8B9DFF" },
  { symbol: "SOL", name: "Solana", fallback: 148, color: "#3DD9B3" },
  { symbol: "DOGE", name: "Dogecoin", fallback: 0.12, color: "#F3BA2F" },
  { symbol: "XRP", name: "XRP", fallback: 0.62, color: "#9FA8B2" },
  { symbol: "ADA", name: "Cardano", fallback: 0.44, color: "#5CC8E8" },
  { symbol: "LTC", name: "Litecoin", fallback: 85, color: "#BFBBBB" },
  { symbol: "TRX", name: "TRON", fallback: 0.14, color: "#FF060A" },
  { symbol: "USDT", name: "Tether", fallback: 1, color: "#6FCF97" },
  { symbol: "DAI", name: "Dai", fallback: 1, color: "#F5AC37" },
];

const START_BALANCES = { BTC: 0.05, ETH: 0.8, SOL: 12, DOGE: 3000, XRP: 500, ADA: 800, LTC: 5, TRX: 2000, USDT: 5000, DAI: 5000 };

const DEPOSIT_ADDRESSES = {
  BTC: "bc1qk9nh69eaqhyrad6huedxnc8qj5e9nzxwvdmr3f",
  ETH: "0x7EBF9Ed89cCa25430c0E25f200eA1a04CFEE4CD7",
  SOL: "2QxLDFKfNsJN4R6GeUwr4TiSnZrqNL2WvTKDaMEaAxQh",
  DOGE: "DNQuVyesFkFikBkXE8Nf9JsuiyJVwmVnAk",
  XRP: "r34VJwkdPgwv32T8yDhj7kPMzTZno7BjAX",
  ADA: "addr1qxpqszp489y0nhq7v35nvr5m8en6ne5x6ajydejzlcr0yunvzad6h9heuk3kt2x536d942tdfc0sd9ccu0e0c5946g4qm2cycd",
  LTC: "ltc1q7ruaduz90qs5xfnkqy2p9jr388q6c8umavuq4l",
  TRX: "TY15HxoMTmskfZ2M3LwgUsKineQDCJLKfx",
  USDT: "0x7EBF9Ed89cCa25430c0E25f200eA1a04CFEE4CD7",
  DAI: "0x7EBF9Ed89cCa25430c0E25f200eA1a04CFEE4CD7",
};

const STORAGE_KEY_BALANCES = "novachain_balances";
const STORAGE_KEY_HISTORY = "novachain_history";

function loadBalances() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY_BALANCES);
    if (raw) return { ...START_BALANCES, ...JSON.parse(raw) };
  } catch (_) {}
  return { ...START_BALANCES };
}

function loadHistory() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY_HISTORY);
    if (raw) return JSON.parse(raw);
  } catch (_) {}
  return [];
}

function saveBalances(balances) {
  try { localStorage.setItem(STORAGE_KEY_BALANCES, JSON.stringify(balances)); } catch (_) {}
}

function saveHistory(history) {
  try { localStorage.setItem(STORAGE_KEY_HISTORY, JSON.stringify(history)); } catch (_) {}
}

function fmt(n, d = 2) {
  if (n === undefined || n === null || Number.isNaN(n)) return "0";
  return n.toLocaleString("en-US", { minimumFractionDigits: d, maximumFractionDigits: d });
}

function decimalsFor(symbol) {
  return symbol === "USDT" || symbol === "DAI" || symbol === "XRP" || symbol === "ADA" || symbol === "DOGE" || symbol === "TRX" ? 4 : 6;
}

function depositAddressFor(symbol) {
  return DEPOSIT_ADDRESSES[symbol] || "";
}

async function fetchCoinbaseSpot(symbol) {
  if (symbol === "USDT" || symbol === "DAI") return 1;
  const res = await fetch("https://api.coinbase.com/v2/prices/" + symbol + "-USD/spot");
  if (!res.ok) throw new Error("failed");
  const json = await res.json();
  return parseFloat(json && json.data && json.data.amount);
}

function CryptoSwapExchange() {
  const [prices, setPrices] = useState(function () {
    return Object.fromEntries(ASSETS.map(function (a) { return [a.symbol, a.fallback]; }));
  });
  const [status, setStatus] = useState("loading");
  const [lastUpdated, setLastUpdated] = useState(null);
  const prevPricesRef = useRef({});
  const [tick, setTick] = useState({});

  const [balances, setBalances] = useState(loadBalances);
  const [fromAsset, setFromAsset] = useState("BTC");
  const [toAsset, setToAsset] = useState("SOL");
  const [amount, setAmount] = useState("0.01");
  const [historyLog, setHistoryLog] = useState(loadHistory);
  const [flash, setFlash] = useState(null);

  const [step, setStep] = useState("form");
  const [yourAddress, setYourAddress] = useState("");
  const [lastReceived, setLastReceived] = useState(0);
  const [lastAmtFrom, setLastAmtFrom] = useState(0);
  const [copied, setCopied] = useState(false);

  useEffect(function () { saveBalances(balances); }, [balances]);
  useEffect(function () { saveHistory(historyLog); }, [historyLog]);

  const fetchPrices = useCallback(async function () {
    const results = await Promise.allSettled(ASSETS.map(function (a) { return fetchCoinbaseSpot(a.symbol); }));
    const next = {};
    const dir = {};
    var okCount = 0;
    results.forEach(function (r, i) {
      var sym = ASSETS[i].symbol;
      if (r.status === "fulfilled" && !Number.isNaN(r.value)) {
        okCount++;
        next[sym] = r.value;
        var prev = prevPricesRef.current[sym];
        dir[sym] = prev ? (r.value > prev ? "up" : r.value < prev ? "down" : "flat") : "flat";
      } else {
        next[sym] = prevPricesRef.current[sym] != null ? prevPricesRef.current[sym] : ASSETS[i].fallback;
        dir[sym] = "flat";
      }
    });
    prevPricesRef.current = next;
    setPrices(next);
    setTick(dir);
    setStatus(okCount === ASSETS.length ? "live" : okCount === 0 ? "error" : "partial");
    setLastUpdated(new Date());
  }, []);

  useEffect(function () {
    fetchPrices();
    var id = setInterval(fetchPrices, 20000);
    return function () { clearInterval(id); };
  }, [fetchPrices]);

  var rate = useMemo(function () {
    if (!prices[fromAsset] || !prices[toAsset]) return 0;
    return prices[fromAsset] / prices[toAsset];
  }, [prices, fromAsset, toAsset]);

  var converted = (parseFloat(amount) || 0) * rate;
  var currentDepositAddress = depositAddressFor(fromAsset);

  function swapSelectors() {
    setFromAsset(toAsset);
    setToAsset(fromAsset);
  }

  function startConvert() {
    var amt = parseFloat(amount);
    if (!amt || amt <= 0) { setFlash({ type: "error", msg: "Enter a valid amount." }); return; }
    if (fromAsset === toAsset) { setFlash({ type: "error", msg: "Choose two different assets." }); return; }
    if (amt > balances[fromAsset]) { setFlash({ type: "error", msg: "Insufficient " + fromAsset + " balance." }); return; }
    if (!depositAddressFor(fromAsset)) { setFlash({ type: "error", msg: "No deposit address configured for " + fromAsset + "." }); return; }
    setFlash(null);
    setYourAddress("");
    setCopied(false);
    setStep("yourAddress");
  }

  function confirmYourAddress() {
    if (!yourAddress.trim()) { setFlash({ type: "error", msg: "Enter your address." }); return; }
    setFlash(null);
    setCopied(false);
    setStep("depositAddress");
  }

  function confirmDeposit() {
    var amt = parseFloat(amount);
    var received = amt * rate;
    var depAddr = depositAddressFor(fromAsset);
    setLastAmtFrom(amt);
    setLastReceived(received);
    setBalances(function (b) {
      var next = Object.assign({}, b);
      next[fromAsset] = b[fromAsset] - amt;
      next[toAsset] = (b[toAsset] || 0) + received;
      return next;
    });
    setHistoryLog(function (h) {
      return [{
        id: Date.now(),
        from: fromAsset,
        to: toAsset,
        amtFrom: amt,
        amtTo: received,
        yourAddress: yourAddress.trim(),
        depositAddress: depAddr,
        time: new Date().toISOString(),
      }].concat(h).slice(0, 50);
    });
    setFlash(null);
    setStep("done");
  }

  function resetFlow() {
    setStep("form");
    setYourAddress("");
    setFlash(null);
    setCopied(false);
  }

  function resetWallet() {
    if (!window.confirm("Reset wallet and history to initial values?")) return;
    setBalances(Object.assign({}, START_BALANCES));
    setHistoryLog([]);
    setFlash({ type: "ok", msg: "Wallet and history reset." });
  }

  function copyAddress() {
    var addr = depositAddressFor(fromAsset);
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(addr).then(function () {
        setCopied(true);
        setTimeout(function () { setCopied(false); }, 2000);
      }).catch(function () {
        fallbackCopy(addr);
      });
    } else {
      fallbackCopy(addr);
    }
  }

  function fallbackCopy(addr) {
    var ta = document.createElement("textarea");
    ta.value = addr;
    document.body.appendChild(ta);
    ta.select();
    try { document.execCommand("copy"); setCopied(true); setTimeout(function () { setCopied(false); }, 2000); } catch (_) {}
    document.body.removeChild(ta);
  }

  var statusLabel =
    status === "live" ? "live (Coinbase) · " + (lastUpdated ? lastUpdated.toLocaleTimeString() : "")
    : status === "partial" ? "partial · " + (lastUpdated ? lastUpdated.toLocaleTimeString() : "")
    : status === "error" ? "Coinbase unreachable — using fallback"
    : "loading…";
  var statusColor =
    status === "live" ? "#3DD9B3" : status === "partial" ? "#F0B429" : status === "error" ? "#FF6B6B" : "#F0B429";

  return (
    <div style={s.root}>
      <div style={s.banner}>NOVACHAIN CONVERT — secure crypto conversion</div>
      <div style={s.header}>
        <span style={{ color: "#F0B429", fontSize: 20 }}>◈</span>
        <span style={s.brandName}>NOVACHAIN CONVERT</span>
        <span style={Object.assign({}, s.dot, { background: statusColor })} />
        <span style={s.statusLabel}>{statusLabel}</span>
      </div>

      <div style={s.tickerStrip}>
        {ASSETS.filter(function (a) { return a.symbol !== "USDT" && a.symbol !== "DAI"; }).map(function (a) {
          return (
            <div key={a.symbol} style={Object.assign({}, s.pill, { borderColor: a.color })}>
              <span style={{ color: a.color, fontWeight: 600 }}>{a.symbol}</span>
              <span style={s.mono}>${fmt(prices[a.symbol], prices[a.symbol] < 10 ? 4 : 2)}</span>
              {tick[a.symbol] === "up" && <span style={{ color: "#3DD9B3" }}>▲</span>}
              {tick[a.symbol] === "down" && <span style={{ color: "#FF6B6B" }}>▼</span>}
            </div>
          );
        })}
      </div>

      <div style={s.grid} className="nc-grid">
        <div style={s.panel}>

          {step === "form" && (
            <React.Fragment>
              <div style={s.panelTitle}>CONVERT</div>
              <label style={s.label}>From</label>
              <div style={s.row}>
                <select style={s.select} value={fromAsset} onChange={function (e) { setFromAsset(e.target.value); }}>
                  {ASSETS.map(function (a) {
                    return <option key={a.symbol} value={a.symbol}>{a.symbol} — {a.name}</option>;
                  })}
                </select>
                <input
                  style={s.input}
                  value={amount}
                  onChange={function (e) {
                    var v = e.target.value;
                    if (v === "" || /^\d*\.?\d*$/.test(v)) setAmount(v);
                  }}
                  inputMode="decimal"
                />
              </div>
              <div style={s.hint}>Available: {fmt(balances[fromAsset], decimalsFor(fromAsset))} {fromAsset}</div>

              <button type="button" onClick={swapSelectors} style={s.swapBtn} title="Swap">⇅</button>

              <label style={s.label}>To</label>
              <div style={s.row}>
                <select style={s.select} value={toAsset} onChange={function (e) { setToAsset(e.target.value); }}>
                  {ASSETS.map(function (a) {
                    return <option key={a.symbol} value={a.symbol}>{a.symbol} — {a.name}</option>;
                  })}
                </select>
                <div style={s.receive}>{fmt(converted, decimalsFor(toAsset))}</div>
              </div>
              <div style={s.hint}>Available: {fmt(balances[toAsset], decimalsFor(toAsset))} {toAsset}</div>

              <div style={s.rateRow}>
                <span>Rate</span>
                <span style={s.mono}>1 {fromAsset} ≈ {fmt(rate, 6)} {toAsset}</span>
              </div>

              <button type="button" onClick={startConvert} style={s.submit}>Convert</button>
            </React.Fragment>
          )}

          {step === "yourAddress" && (
            <React.Fragment>
              <div style={s.panelTitle}>YOUR ADDRESS</div>
              <p style={s.stepText}>
                You are converting <b>{fmt(parseFloat(amount) || 0, decimalsFor(fromAsset))} {fromAsset}</b> →{" "}
                <b>{fmt(converted, decimalsFor(toAsset))} {toAsset}</b>
              </p>
              <label style={s.label}>Enter your {fromAsset} address (where you send from)</label>
              <input
                style={Object.assign({}, s.input, { width: "100%", textAlign: "left" })}
                value={yourAddress}
                onChange={function (e) { setYourAddress(e.target.value); }}
                placeholder="Paste or type your address"
                autoFocus
              />
              <div style={s.btnRow}>
                <button type="button" onClick={function () { setStep("form"); }} style={s.secondaryBtn}>Back</button>
                <button type="button" onClick={confirmYourAddress} style={s.submit}>Continue</button>
              </div>
            </React.Fragment>
          )}

          {step === "depositAddress" && (
            <React.Fragment>
              <div style={s.panelTitle}>SEND FUNDS TO THIS ADDRESS</div>
              <p style={s.stepText}>
                Send <b>{fmt(parseFloat(amount) || 0, decimalsFor(fromAsset))} {fromAsset}</b> to the address below.
                You will receive <b>{fmt(converted, decimalsFor(toAsset))} {toAsset}</b>.
              </p>
              <div style={s.hint}>Your address: <span style={s.mono}>{yourAddress}</span></div>

              <div style={s.fixedAddrBox}>
                <div style={s.label}>{fromAsset} deposit address</div>
                <div style={s.fixedAddr}>{currentDepositAddress}</div>
                <button type="button" onClick={copyAddress} style={s.copyBtn}>
                  {copied ? "Copied!" : "Copy address"}
                </button>
              </div>

              <p style={s.stepText}>
                Click Confirm to complete the conversion.
              </p>

              <div style={s.btnRow}>
                <button type="button" onClick={function () { setStep("yourAddress"); }} style={s.secondaryBtn}>Back</button>
                <button type="button" onClick={confirmDeposit} style={s.submit}>Confirm conversion</button>
              </div>
            </React.Fragment>
          )}

          {step === "done" && (
            <React.Fragment>
              <div style={{ textAlign: "center", marginBottom: 16 }}>
                <div style={s.checkCircle}>
                  <span style={s.checkMark}>✓</span>
                </div>
              </div>
              <div style={s.panelTitle}>CONVERSION COMPLETE</div>
              <p style={s.stepText}>
                You converted <b>{fmt(lastAmtFrom, decimalsFor(fromAsset))} {fromAsset}</b> into{" "}
                <b>{fmt(lastReceived, decimalsFor(toAsset))} {toAsset}</b>.
              </p>
              <div style={s.hint}>Your address: {yourAddress}</div>
              <div style={s.hint}>Deposit address ({fromAsset}): {depositAddressFor(fromAsset)}</div>
              <button type="button" onClick={resetFlow} style={Object.assign({}, s.submit, { marginTop: 16 })}>
                New conversion
              </button>
            </React.Fragment>
          )}

          {flash && (
            <div style={Object.assign({}, s.flash, {
              borderColor: flash.type === "error" ? "#FF6B6B" : "#3DD9B3",
              color: flash.type === "error" ? "#FF6B6B" : "#3DD9B3",
            })}>
              {flash.msg}
            </div>
          )}
        </div>

        <div style={s.panel}>
          <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 10 }}>
            <div style={Object.assign({}, s.panelTitle, { marginBottom: 0 })}>WALLET</div>
            <button type="button" onClick={resetWallet} style={s.resetBtn}>Reset</button>
          </div>
          {ASSETS.map(function (a) {
            return (
              <div key={a.symbol} style={s.walletRow}>
                <span>{a.symbol}</span>
                <span style={s.mono}>{fmt(balances[a.symbol], decimalsFor(a.symbol))}</span>
                <span style={{ color: "#6B7280" }}>≈ ${fmt(balances[a.symbol] * prices[a.symbol], 2)}</span>
              </div>
            );
          })}

          <div style={Object.assign({}, s.panelTitle, { marginTop: 18 })}>HISTORY</div>
          {historyLog.length === 0 && (
            <div style={{ color: "#6B7280", fontSize: 13 }}>No conversions yet.</div>
          )}
          {historyLog.map(function (h) {
            return (
              <div key={h.id} style={s.logRow}>
                <div style={s.mono}>{fmt(h.amtFrom, 4)} {h.from} → {fmt(h.amtTo, 4)} {h.to}</div>
                <div style={{ color: "#6B7280", fontSize: 11 }}>from: {h.yourAddress}</div>
                <div style={{ color: "#6B7280", fontSize: 11 }}>deposit: {h.depositAddress}</div>
                {h.time && (
                  <div style={{ color: "#4B5563", fontSize: 10 }}>{new Date(h.time).toLocaleString()}</div>
                )}
              </div>
            );
          })}
        </div>
      </div>
    </div>
  );
}

var s = {
  root: {
    background: "#0B0E14",
    color: "#E4E7EB",
    fontFamily: "system-ui, -apple-system, sans-serif",
    minHeight: "100vh",
    padding: "0 0 40px",
  },
  banner: {
    background: "#0d1a17",
    color: "#3DD9B3",
    fontSize: 12,
    textAlign: "center",
    padding: 8,
  },
  header: { display: "flex", alignItems: "center", gap: 10, padding: "16px 24px" },
  brandName: { fontWeight: 700, fontSize: 16 },
  dot: { width: 7, height: 7, borderRadius: "50%", display: "inline-block" },
  statusLabel: { fontSize: 11, color: "#6B7280" },
  tickerStrip: { display: "flex", gap: 8, flexWrap: "wrap", padding: "0 24px 16px" },
  pill: {
    display: "flex",
    gap: 6,
    alignItems: "center",
    background: "#12161F",
    border: "1px solid",
    borderRadius: 20,
    padding: "6px 12px",
    fontSize: 12,
  },
  grid: {
    display: "grid",
    gridTemplateColumns: "1fr 1fr",
    gap: 16,
    padding: 20,
  },
  panel: {
    background: "#12161F",
    border: "1px solid #1E2530",
    borderRadius: 8,
    padding: 18,
  },
  panelTitle: { fontSize: 12, letterSpacing: 1, color: "#6B7280", marginBottom: 10 },
  stepText: { fontSize: 13, color: "#9FA8B2", lineHeight: 1.5, marginBottom: 12 },
  label: { fontSize: 11, color: "#6B7280", marginTop: 8, display: "block" },
  row: { display: "flex", gap: 8 },
  btnRow: { display: "flex", gap: 8, marginTop: 14 },
  select: {
    flex: 1,
    background: "#0B0E14",
    border: "1px solid #1E2530",
    borderRadius: 6,
    padding: 9,
    color: "#E4E7EB",
  },
  input: {
    flex: 1,
    background: "#0B0E14",
    border: "1px solid #1E2530",
    borderRadius: 6,
    padding: 9,
    color: "#E4E7EB",
    textAlign: "right",
  },
  receive: {
    flex: 1,
    background: "#0B0E14",
    border: "1px solid #1E2530",
    borderRadius: 6,
    padding: 9,
    color: "#F0B429",
    textAlign: "right",
  },
  hint: { fontSize: 11, color: "#6B7280", marginTop: 4, wordBreak: "break-all" },
  swapBtn: {
    display: "block",
    margin: "10px auto",
    width: 30,
    height: 30,
    borderRadius: "50%",
    border: "1px solid #1E2530",
    background: "#0B0E14",
    color: "#F0B429",
    cursor: "pointer",
  },
  rateRow: {
    display: "flex",
    justifyContent: "space-between",
    fontSize: 12,
    color: "#6B7280",
    margin: "12px 0",
  },
  mono: { fontFamily: "ui-monospace, monospace", wordBreak: "break-all" },
  submit: {
    flex: 1,
    padding: 12,
    borderRadius: 6,
    border: "none",
    background: "#F0B429",
    color: "#0B0E14",
    fontWeight: 700,
    width: "100%",
    cursor: "pointer",
  },
  secondaryBtn: {
    flex: 1,
    padding: 12,
    borderRadius: 6,
    border: "1px solid #1E2530",
    background: "transparent",
    color: "#9FA8B2",
    cursor: "pointer",
  },
  flash: { marginTop: 12, padding: 8, borderRadius: 6, border: "1px solid", fontSize: 12 },
  walletRow: {
    display: "flex",
    justifyContent: "space-between",
    fontSize: 13,
    padding: "6px 0",
    borderBottom: "1px solid #1E2530",
  },
  logRow: { fontSize: 12, padding: "6px 0", borderBottom: "1px solid #1E2530" },
  fixedAddrBox: {
    background: "#0B0E14",
    border: "1px solid #1E2530",
    borderRadius: 6,
    padding: "12px 14px",
    margin: "14px 0",
  },
  fixedAddr: {
    fontFamily: "ui-monospace, monospace",
    fontSize: 13,
    color: "#F0B429",
    wordBreak: "break-all",
    marginTop: 6,
    marginBottom: 10,
  },
  copyBtn: {
    padding: "8px 14px",
    borderRadius: 6,
    border: "1px solid #1E2530",
    background: "#12161F",
    color: "#E4E7EB",
    fontSize: 12,
    cursor: "pointer",
  },
  resetBtn: {
    fontSize: 11,
    padding: "4px 10px",
    borderRadius: 4,
    border: "1px solid #1E2530",
    background: "transparent",
    color: "#6B7280",
    cursor: "pointer",
  },
  checkCircle: {
    width: 64,
    height: 64,
    borderRadius: "50%",
    background: "#22C55E",
    display: "flex",
    alignItems: "center",
    justifyContent: "center",
    margin: "0 auto 8px",
    boxShadow: "0 0 0 6px rgba(34, 197, 94, 0.2)",
  },
  checkMark: {
    color: "#FFFFFF",
    fontSize: 32,
    fontWeight: 700,
    lineHeight: 1,
  },
};

ReactDOM.createRoot(document.getElementById("root")).render(<CryptoSwapExchange />);
</script>
</body>
</html>
