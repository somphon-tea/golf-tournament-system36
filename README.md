# golf-tournament-system36
Golf Tournament - System 36 Handicap &amp; Flight Calculator
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minimal Golf Score & System 36</title>
    <style>
        :root {
            --bg-color: #f7f9f6;
            --card-bg: #ffffff;
            --text-main: #4a5568;
            --pastel-green: #e8f5e9;
            --pastel-blue: #e3f2fd;
            --pastel-pink: #ffeae8;
            --pastel-yellow: #fff9db;
            --accent-mint: #a3e4d7;
            --border-radius: 16px;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif, 'Helvetica Neue', Arial;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            padding: 40px 20px;
            display: flex;
            justify-content: center;
        }

        .container {
            width: 100%;
            max-width: 1000px;
        }

        header {
            text-align: center;
            margin-bottom: 40px;
        }

        header h1 {
            font-size: 2.5rem;
            color: #6b8e23;
            font-weight: 400;
            margin-bottom: 8px;
        }

        header p {
            color: #a0aec0;
            font-size: 1rem;
        }

        .card {
            background: var(--card-bg);
            border-radius: var(--border-radius);
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.03);
            margin-bottom: 30px;
        }

        h2 {
            font-size: 1.3rem;
            margin-bottom: 20px;
            font-weight: 500;
            color: #5a6578;
            border-left: 4px solid var(--accent-mint);
            padding-left: 10px;
        }

        /* Form Styling */
        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 15px;
            margin-bottom: 20px;
        }

        .input-group {
            display: flex;
            flex-direction: column;
        }

        .input-group label {
            font-size: 0.85rem;
            margin-bottom: 6px;
            color: #718096;
        }

        .input-group input {
            padding: 12px;
            border: 1px solid #e2e8f0;
            border-radius: 10px;
            outline: none;
            font-size: 1rem;
            transition: all 0.2s;
            background-color: #fafbfc;
        }

        .input-group input:focus {
            border-color: #b2e2d7;
            background-color: #fff;
        }

        button {
            background-color: #cce3de;
            color: #4a5c54;
            border: none;
            padding: 12px 24px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 500;
            transition: background 0.2s;
            display: inline-block;
        }

        button:hover {
            background-color: #a4c3b2;
        }

        /* Table Styling */
        .table-responsive {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            margin-top: 10px;
        }

        th, td {
            padding: 14px;
            border-bottom: 1px solid #edf2f7;
            font-size: 0.95rem;
        }

        th {
            background-color: #f7fafc;
            color: #718096;
            font-weight: 500;
        }

        /* Flight Badges */
        .badge {
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: bold;
        }
        .badge-A { background-color: var(--pastel-pink); color: #c53030; }
        .badge-B { background-color: var(--pastel-blue); color: #2b6cb0; }
        .badge-C { background-color: var(--pastel-green); color: #2f855a; }

        /* Dashboard/Results Grid */
        .results-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }

        .flight-card {
            background: #fff;
            border: 1px solid #edf2f7;
            border-radius: var(--border-radius);
            padding: 20px;
        }

        .flight-card.card-A { border-top: 5px solid #ffcad4; }
        .flight-card.card-B { border-top: 5px solid #b5e2fa; }
        .flight-card.card-C { border-top: 5px solid #b7e4c7; }

        .winner-box {
            margin-top: 15px;
            padding: 12px;
            border-radius: 10px;
            background-color: #f8fafc;
        }

        .winner-title {
            font-size: 0.8rem;
            text-transform: uppercase;
            color: #a0aec0;
            letter-spacing: 0.5px;
            margin-bottom: 4px;
        }

        .winner-name {
            font-weight: 600;
            color: #2d3748;
        }

        .winner-score {
            font-size: 0.9rem;
            color: #718096;
        }

        .no-data {
            color: #a0aec0;
            font-style: italic;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

<div class="container">
    <header>
        <h1>Golf Tournament</h1>
        <p>System 36 Handicap & Flight Calculator</p>
    </header>

    <div class="card">
        <h2>เพิ่มข้อมูลผู้เล่น</h2>
        <form id="playerForm" onsubmit="addPlayer(event)">
            <div class="form-grid">
                <div class="input-group">
                    <label for="playerName">ชื่อผู้เล่น</label>
                    <input type="text" id="playerName" placeholder="เช่น กอล์ฟ ดีเด่น" required>
                </div>
                <div class="input-group">
                    <label for="grossScore">Gross Score (คะแนนรวม)</label>
                    <input type="number" id="grossScore" min="30" max="150" placeholder="เช่น 85" required>
                </div>
                <div class="input-group">
                    <label for="parCount">จำนวนหลุมที่ได้ Par ขึ้นไป</label>
                    <input type="number" id="parCount" min="0" max="18" placeholder="0-18" required>
                </div>
                <div class="input-group">
                    <label for="bogeyCount">จำนวนหลุมที่ได้ Bogey</label>
                    <input type="number" id="bogeyCount" min="0" max="18" placeholder="0-18" required>
                </div>
            </div>
            <button type="submit">บันทึกและคำนวณ</button>
        </form>
    </div>

    <div class="card">
        <h2>สรุปผู้ชนะแต่ละ Flight</h2>
        <div class="results-grid" id="winnersContainer">
            <div class="flight-card card-A">
                <h3>Flight A <span class="badge badge-A">HC 0 - 12</span></h3>
                <div id="winnerA" class="no-data">ยังไม่มีข้อมูล</div>
            </div>
            <div class="flight-card card-B">
                <h3>Flight B <span class="badge badge-B">HC 13 - 18</span></h3>
                <div id="winnerB" class="no-data">ยังไม่มีข้อมูล</div>
            </div>
            <div class="flight-card card-C">
                <h3>Flight C <span class="badge badge-C">HC 19++</span></h3>
                <div id="winnerC" class="no-data">ยังไม่มีข้อมูล</div>
            </div>
        </div>
    </div>

    <div class="card">
        <h2>รายชื่อและคะแนนทั้งหมด</h2>
        <div class="table-responsive">
            <table>
                <thead>
                    <tr>
                        <th>ชื่อผู้เล่น</th>
                        <th>Gross</th>
                        <th>Par+ (หลุม)</th>
                        <th>Bogey (หลุม)</th>
                        <th>Handicap (S36)</th>
                        <th>Net Score</th>
                        <th>Flight</th>
                    </tr>
                </thead>
                <tbody id="playerTableBody">
                    <tr>
                        <td colspan="7" style="text-align: center; color: #a0aec0;">ยังไม่มีข้อมูลผู้แข่งขัน เพิ่มข้อมูลด้านบนได้เลย</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
</div>

<script>
    // อาร์เรย์สำหรับเก็บข้อมูลผู้เล่นทั้งหมด
    let players = [];

    function addPlayer(event) {
        event.preventDefault();

        const name = document.getElementById('playerName').value;
        const gross = parseInt(document.getElementById('grossScore').value);
        const pars = parseInt(document.getElementById('parCount').value);
        const bogeys = parseInt(document.getElementById('bogeyCount').value);

        // ตรวจสอบความถูกต้อง: ผลรวมจำนวนหลุมต้องไม่เกิน 18 หลุม
        if ((pars + bogeys) > 18) {
            alert("⚠️ จำนวนหลุมรวม (Par + Bogey) ต้องไม่เกิน 18 หลุมครับกรุณาตรวจสอบใหม่");
            return;
        }

        // --- คำนวณ System 36 ---
        // Par หรือดีกว่า = 2 แต้ม, Bogey = 1 แต้ม, Double Bogey หรือแย่กว่า = 0 แต้ม
        const system36Points = (pars * 2) + (bogeys * 1);
        const handicap = 36 - system36Points;
        const net = gross - handicap;

        // --- แบ่ง Flight ---
        let flight = 'C';
        if (handicap <= 12) {
            flight = 'A';
        } else if (handicap <= 18) {
            flight = 'B';
        }

        // บันทึกข้อมูลลง Array
        players.push({ name, gross, pars, bogeys, handicap, net, flight });

        // รีเซ็ตฟอร์ม
        document.getElementById('playerForm').reset();

        // อัปเดตหน้าจอ
        updatePlayerTable();
        calculateWinners();
    }

    function updatePlayerTable() {
        const tbody = document.getElementById('playerTableBody');
        if (players.length === 0) {
            tbody.innerHTML = `<tr><td colspan="7" style="text-align: center; color: #a0aec0;">ยังไม่มีข้อมูลผู้แข่งขัน เพิ่มข้อมูลด้านบนได้เลย</td></tr>`;
            return;
        }

        tbody.innerHTML = players.map(p => `
            <tr>
                <strong><td>${p.name}</td></strong>
                <td>${p.gross}</td>
                <td>${p.pars}</td>
                <td>${p.bogeys}</td>
                <td>${p.handicap}</td>
                <strong><td>${p.net}</td></strong>
                <td><span class="badge badge-${p.flight}">Flight ${p.flight}</span></td>
            </tr>
        `).join('');
    }

    function calculateWinners() {
        const flights = ['A', 'B', 'C'];

        flights.forEach(f => {
            const flightPlayers = players.filter(p => p.flight === f);
            const container = document.getElementById(`winner${f}`);

            if (flightPlayers.length === 0) {
                container.innerHTML = `<div class="no-data">ยังไม่มีข้อมูล</div>`;
                return;
            }

            // หา Low Gross (คนที่ได้ Gross น้อยที่สุด)
            let lowGrossPlayer = flightPlayers.reduce((min, p) => p.gross < min.gross ? p : min, flightPlayers[0]);
            
            // หา Low Net (คนที่ได้ Net น้อยที่สุด)
            let lowNetPlayer = flightPlayers.reduce((min, p) => p.net < min.net ? p : min, flightPlayers[0]);

            container.innerHTML = `
                <div class="winner-box">
                    <div class="winner-title">🏆 Low Gross Winner</div>
                    <div class="winner-name">${lowGrossPlayer.name}</div>
                    <div class="winner-score">Gross: ${lowGrossPlayer.gross} | Net: ${lowGrossPlayer.net} | HC: ${lowGrossPlayer.handicap}</div>
                </div>
                <div class="winner-box">
                    <div class="winner-title">🏆 Low Net Winner</div>
                    <div class="winner-name">${lowNetPlayer.name}</div>
                    <div class="winner-score">Net: ${lowNetPlayer.net} | Gross: ${lowNetPlayer.gross} | HC: ${lowNetPlayer.handicap}</div>
                </div>
            `;
        });
    }
</script>

</body>
</html>
