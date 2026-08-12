<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Medical Care Dashboard</title>

    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: Arial, Helvetica, sans-serif;
        }

        body {
            background: #f4f7fb;
            color: #1f2937;
        }

        .app {
            display: flex;
            min-height: 100vh;
        }

        /* =========================
           Sidebar
        ========================== */
        .sidebar {
            width: 240px;
            background: #ffffff;
            border-right: 1px solid #e5e7eb;
            padding: 25px 15px;
            position: fixed;
            left: 0;
            top: 0;
            bottom: 0;
        }

        .logo {
            font-size: 22px;
            font-weight: bold;
            color: #2563eb;
            padding: 0 15px 30px;
        }

        .nav-item {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 13px 15px;
            margin-bottom: 6px;
            border-radius: 10px;
            cursor: pointer;
            color: #64748b;
            transition: 0.2s;
        }

        .nav-item:hover,
        .nav-item.active {
            background: #eff6ff;
            color: #2563eb;
        }

        .nav-icon {
            font-size: 19px;
        }

        /* =========================
           Main
        ========================== */
        .main {
            margin-left: 240px;
            width: calc(100% - 240px);
            padding: 30px;
        }

        .topbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
        }

        .topbar h1 {
            font-size: 28px;
            margin-bottom: 5px;
        }

        .topbar p {
            color: #64748b;
        }

        .doctor {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .avatar {
            width: 45px;
            height: 45px;
            background: #2563eb;
            color: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
        }

        /* =========================
           Cards
        ========================== */
        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-bottom: 25px;
        }

        .stat-card {
            background: white;
            border-radius: 14px;
            padding: 22px;
            border: 1px solid #e5e7eb;
            box-shadow: 0 2px 8px rgba(0,0,0,0.03);
        }

        .stat-title {
            color: #64748b;
            font-size: 14px;
            margin-bottom: 10px;
        }

        .stat-number {
            font-size: 30px;
            font-weight: bold;
        }

        .stat-icon {
            float: right;
            font-size: 26px;
        }

        /* =========================
           Dashboard Grid
        ========================== */
        .dashboard-grid {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 20px;
            margin-bottom: 25px;
        }

        .card {
            background: white;
            border-radius: 14px;
            padding: 22px;
            border: 1px solid #e5e7eb;
            box-shadow: 0 2px 8px rgba(0,0,0,0.03);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .card-header h2 {
            font-size: 18px;
        }

        /* =========================
           Alerts
        ========================== */
        .alert {
            padding: 14px;
            border-radius: 10px;
            margin-bottom: 12px;
            font-size: 14px;
        }

        .alert.warning {
            background: #fff7ed;
            color: #c2410c;
        }

        .alert.danger {
            background: #fef2f2;
            color: #dc2626;
        }

        .alert.info {
            background: #eff6ff;
            color: #2563eb;
        }

        /* =========================
           Search
        ========================== */
        .search-box {
            margin-bottom: 15px;
        }

        .search-box input {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #d1d5db;
            border-radius: 9px;
            outline: none;
            font-size: 14px;
        }

        .search-box input:focus {
            border-color: #2563eb;
        }

        /* =========================
           Table
        ========================== */
        .table-container {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            padding: 14px;
            text-align: left;
            border-bottom: 1px solid #e5e7eb;
            white-space: nowrap;
        }

        th {
            color: #64748b;
            font-size: 13px;
            font-weight: 600;
        }

        td {
            font-size: 14px;
        }

        .status {
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
        }

        .stable {
            background: #dcfce7;
            color: #15803d;
        }

        .attention {
            background: #fef3c7;
            color: #b45309;
        }

        .critical {
            background: #fee2e2;
            color: #dc2626;
        }

        /* =========================
           Vital Signs
        ========================== */
        .vitals {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 15px;
            margin-top: 20px;
        }

        .vital {
            background: #f8fafc;
            border-radius: 10px;
            padding: 15px;
        }

        .vital-label {
            color: #64748b;
            font-size: 12px;
            margin-bottom: 7px;
        }

        .vital-value {
            font-size: 20px;
            font-weight: bold;
        }

        /* =========================
           Mobile
        ========================== */
        @media (max-width: 1000px) {
            .stats {
                grid-template-columns: 1fr;
            }

            .dashboard-grid {
                grid-template-columns: 1fr;
            }

            .vitals {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 700px) {
            .sidebar {
                width: 70px;
                padding: 20px 8px;
            }

            .logo {
                font-size: 0;
                text-align: center;
                padding: 0 0 25px;
            }

            .logo::after {
                content: "🏥";
                font-size: 25px;
            }

            .nav-item {
                justify-content: center;
                padding: 14px 5px;
            }

            .nav-text {
                display: none;
            }

            .main {
                margin-left: 70px;
                width: calc(100% - 70px);
                padding: 20px;
            }

            .topbar h1 {
                font-size: 22px;
            }

            .doctor-name {
                display: none;
            }

            .vitals {
                grid-template-columns: 1fr 1fr;
            }
        }
    </style>
</head>

<body>

<div class="app">

    <!-- Sidebar -->
    <aside class="sidebar">

        <div class="logo">
            MediCare
        </div>

        <div class="nav-item active">
            <span class="nav-icon">📊</span>
            <span class="nav-text">Dashboard</span>
        </div>

        <div class="nav-item">
            <span class="nav-icon">👥</span>
            <span class="nav-text">Patients</span>
        </div>

        <div class="nav-item">
            <span class="nav-icon">📅</span>
            <span class="nav-text">Appointments</span>
        </div>

        <div class="nav-item">
            <span class="nav-icon">📋</span>
            <span class="nav-text">Medical Records</span>
        </div>

    </aside>


    <!-- Main Content -->
    <main class="main">

        <!-- Top Bar -->
        <div class="topbar">

            <div>
                <h1>Medical Care Dashboard</h1>
                <p>Overview of today's medical activities</p>
            </div>

            <div class="doctor">
                <div class="doctor-name">
                    <strong>Dr. Alex Chen</strong><br>
                    <small>Medical Staff</small>
                </div>

                <div class="avatar">
                    AC
                </div>
            </div>

        </div>


        <!-- Statistics -->
        <section class="stats">

            <div class="stat-card">
                <span class="stat-icon">👥</span>
                <div class="stat-title">Total Patients</div>
                <div class="stat-number">128</div>
            </div>

            <div class="stat-card">
                <span class="stat-icon">📅</span>
                <div class="stat-title">Today's Appointments</div>
                <div class="stat-number">24</div>
            </div>

            <div class="stat-card">
                <span class="stat-icon">⚠️</span>
                <div class="stat-title">Patients Requiring Attention</div>
                <div class="stat-number">5</div>
            </div>

        </section>


        <!-- Chart + Alerts -->
        <section class="dashboard-grid">

            <!-- Chart -->
            <div class="card">

                <div class="card-header">
                    <h2>Vital Signs Trend</h2>
                    <span>Last 7 Days</span>
                </div>

                <canvas id="vitalChart"></canvas>

            </div>


            <!-- Alerts -->
            <div class="card">

                <div class="card-header">
                    <h2>Medical Alerts</h2>
                </div>

                <div class="alert danger">
                    🔴 Patient P-1004 has low SpO₂.
                </div>

                <div class="alert warning">
                    🟠 Patient P-1007 has elevated blood pressure.
                </div>

                <div class="alert warning">
                    🟠 Patient P-1012 requires follow-up.
                </div>

                <div class="alert info">
                    🔵 3 appointments are scheduled within 1 hour.
                </div>

            </div>

        </section>


        <!-- Patient List -->
        <section class="card">

            <div class="card-header">
                <h2>Patient List</h2>
            </div>

            <div class="search-box">
                <input
                    type="text"
                    id="searchInput"
                    placeholder="Search by patient ID or name..."
                    onkeyup="searchPatients()"
                >
            </div>

            <div class="table-container">

                <table>

                    <thead>
                        <tr>
                            <th>Patient ID</th>
                            <th>Name</th>
                            <th>Age</th>
                            <th>Gender</th>
                            <th>Status</th>
                        </tr>
                    </thead>

                    <tbody id="patientTable">

                        <tr>
                            <td>P-1001</td>
                            <td>John Smith</td>
                            <td>45</td>
                            <td>Male</td>
                            <td>
                                <span class="status stable">Stable</span>
                            </td>
                        </tr>

                        <tr>
                            <td>P-1002</td>
                            <td>Emily Johnson</td>
                            <td>52</td>
                            <td>Female</td>
                            <td>
                                <span class="status stable">Stable</span>
                            </td>
                        </tr>

                        <tr>
                            <td>P-1003</td>
                            <td>Michael Brown</td>
                            <td>67</td>
                            <td>Male</td>
                            <td>
                                <span class="status attention">Attention</span>
                            </td>
                        </tr>

                        <tr>
                            <td>P-1004</td>
                            <td>Sarah Wilson</td>
                            <td>71</td>
                            <td>Female</td>
                            <td>
                                <span class="status critical">Critical</span>
                            </td>
                        </tr>

                        <tr>
                            <td>P-1005</td>
                            <td>David Lee</td>
                            <td>38</td>
                            <td>Male</td>
                            <td>
                                <span class="status stable">Stable</span>
                            </td>
                        </tr>

                        <tr>
                            <td>P-1006</td>
                            <td>Linda Davis</td>
                            <td>59</td>
                            <td>Female</td>
                            <td>
                                <span class="status stable">Stable</span>
                            </td>
                        </tr>

                        <tr>
                            <td>P-1007</td>
                            <td>Robert Miller</td>
                            <td>63</td>
                            <td>Male</td>
                            <td>
                                <span class="status attention">Attention</span>
                            </td>
                        </tr>

                    </tbody>

                </table>

            </div>

        </section>


        <!-- Selected Patient -->
        <section class="card" style="margin-top:25px;">

            <div class="card-header">
                <h2>Patient Vital Signs — P-1004</h2>
            </div>

            <div class="vitals">

                <div class="vital">
                    <div class="vital-label">Blood Pressure</div>
                    <div class="vital-value">158/94</div>
                </div>

                <div class="vital">
                    <div class="vital-label">Heart Rate</div>
                    <div class="vital-value">96 bpm</div>
                </div>

                <div class="vital">
                    <div class="vital-label">Temperature</div>
                    <div class="vital-value">37.8 °C</div>
                </div>

                <div class="vital">
                    <div class="vital-label">SpO₂</div>
                    <div class="vital-value">91%</div>
                </div>

            </div>

        </section>

    </main>

</div>


<script>

    /* =========================
       Patient Search
    ========================== */

    function searchPatients() {

        const input =
            document.getElementById("searchInput")
            .value
            .toLowerCase();

        const rows =
            document.querySelectorAll("#patientTable tr");

        rows.forEach(row => {

            const text =
                row.textContent.toLowerCase();

            if (text.includes(input)) {
                row.style.display = "";
            } else {
                row.style.display = "none";
            }

        });

    }


    /* =========================
       Navigation
    ========================== */

    const navItems =
        document.querySelectorAll(".nav-item");

    navItems.forEach(item => {

        item.addEventListener("click", () => {

            navItems.forEach(nav =>
                nav.classList.remove("active")
            );

            item.classList.add("active");

        });

    });


    /* =========================
       Vital Signs Chart
    ========================== */

    const ctx =
        document.getElementById("vitalChart");

    new Chart(ctx, {

        type: "line",

        data: {

            labels: [
                "Mon",
                "Tue",
                "Wed",
                "Thu",
                "Fri",
                "Sat",
                "Sun"
            ],

            datasets: [

                {
                    label: "Heart Rate (bpm)",

                    data: [
                        78,
                        82,
                        80,
                        85,
                        83,
                        88,
                        84
                    ],

                    borderWidth: 2,

                    tension: 0.3
                },

                {
                    label: "SpO₂ (%)",

                    data: [
                        98,
                        97,
                        98,
                        96,
                        97,
                        95,
                        96
                    ],

                    borderWidth: 2,

                    tension: 0.3
                }

            ]

        },

        options: {

            responsive: true,

            plugins: {

                legend: {
                    display: true
                }

            },

            scales: {

                y: {
                    beginAtZero: false
                }

            }

        }

    });

</script>

</body>
</html># medical-care
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Medical Care Dashboard</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background: #f4f7fb;
            color: #1f2937;
        }

        /* ===== Layout ===== */

        .container {
            display: flex;
            min-height: 100vh;
        }

        /* ===== Sidebar ===== */

        .sidebar {
            width: 240px;
            background: #ffffff;
            border-right: 1px solid #e5e7eb;
            padding: 25px 15px;
            position: fixed;
            top: 0;
            bottom: 0;
            left: 0;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #2563eb;
            margin-bottom: 35px;
            padding-left: 10px;
        }

        .menu {
            list-style: none;
        }

        .menu li {
            margin-bottom: 8px;
        }

        .menu a {
            display: block;
            padding: 14px 15px;
            text-decoration: none;
            color: #64748b;
            border-radius: 10px;
            transition: 0.2s;
        }

        .menu a:hover,
        .menu a.active {
            background: #eff6ff;
            color: #2563eb;
        }

        /* ===== Main Content ===== */

        .main {
            margin-left: 240px;
            width: calc(100% - 240px);
            padding: 30px;
        }

        /* ===== Header ===== */

        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
        }

        .header h1 {
            font-size: 28px;
            margin-bottom: 6px;
        }

        .header p {
            color: #64748b;
        }

        .doctor {
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .avatar {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: #2563eb;
            color: white;
            display: flex;
            justify-content: center;
            align-items: center;
            font-weight: bold;
        }

        /* ===== Statistics ===== */

        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-bottom: 25px;
        }

        .stat-card {
            background: white;
            padding: 25px;
            border-radius: 14px;
            border: 1px solid #e5e7eb;
        }

        .stat-card h3 {
            font-size: 14px;
            color: #64748b;
            margin-bottom: 12px;
        }

        .stat-card .number {
            font-size: 32px;
            font-weight: bold;
        }

        /* ===== Dashboard Grid ===== */

        .dashboard-grid {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 20px;
            margin-bottom: 25px;
        }

        .card {
            background: white;
            border-radius: 14px;
            border: 1px solid #e5e7eb;
            padding: 22px;
        }

        .card h2 {
            font-size: 18px;
            margin-bottom: 20px;
        }

        /* ===== Alerts ===== */

        .alert {
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 12px;
            font-size: 14px;
        }

        .alert-danger {
            background: #fee2e2;
            color: #b91c1c;
        }

        .alert-warning {
            background: #fef3c7;
            color: #92400e;
        }

        .alert-info {
            background: #dbeafe;
            color: #1d4ed8;
        }

        /* ===== Patient Table ===== */

        .table-container {
            overflow-x: auto;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            padding: 15px;
            text-align: left;
            border-bottom: 1px solid #e5e7eb;
        }

        th {
            color: #64748b;
            font-size: 13px;
        }

        td {
            font-size: 14px;
        }

        .status {
            display: inline-block;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
        }

        .stable {
            background: #dcfce7;
            color: #15803d;
        }

        .attention {
            background: #fef3c7;
            color: #b45309;
        }

        .critical {
            background: #fee2e2;
            color: #dc2626;
        }

        /* ===== Mobile ===== */

        @media (max-width: 900px) {

            .stats {
                grid-template-columns: 1fr;
            }

            .dashboard-grid {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 650px) {

            .sidebar {
                width: 70px;
                padding: 20px 8px;
            }

            .logo {
                font-size: 0;
                text-align: center;
            }

            .logo::after {
                content: "🏥";
                font-size: 25px;
            }

            .menu a {
                text-align: center;
                font-size: 0;
            }

            .menu a::first-letter {
                font-size: 20px;
            }

            .main {
                margin-left: 70px;
                width: calc(100% - 70px);
                padding: 20px;
            }

            .header h1 {
                font-size: 22px;
            }

            .doctor-name {
                display: none;
            }
        }
    </style>
</head>

<body>

<div class="container">

    <!-- ================= Sidebar ================= -->

    <aside class="sidebar">

        <div class="logo">
            MediCare
        </div>

        <ul class="menu">

            <li>
                <a href="#" class="active">
                    📊 Dashboard
                </a>
            </li>

            <li>
                <a href="#">
                    👥 Patients
                </a>
            </li>

            <li>
                <a href="#">
                    📅 Appointments
                </a>
            </li>

            <li>
                <a href="#">
                    📋 Medical Records
                </a>
            </li>

        </ul>

    </aside>


    <!-- ================= Main ================= -->

    <main class="main">

        <!-- Header -->

        <header class="header">

            <div>
                <h1>Medical Care Dashboard</h1>
                <p>Welcome back, Dr. Chen</p>
            </div>

            <div class="doctor">

                <div class="doctor-name">
                    <strong>Dr. Alex Chen</strong>
                    <br>
                    <small>Medical Staff</small>
                </div>

                <div class="avatar">
                    AC
                </div>

            </div>

        </header>


        <!-- ================= Statistics ================= -->

        <section class="stats">

            <div class="stat-card">

                <h3>Total Patients</h3>

                <div class="number">
                    128
                </div>

            </div>


            <div class="stat-card">

                <h3>Today's Appointments</h3>

                <div class="number">
                    24
                </div>

            </div>


            <div class="stat-card">

                <h3>Patients Requiring Attention</h3>

                <div class="number">
                    5
                </div>

            </div>

        </section>


        <!-- ================= Dashboard Cards ================= -->

        <section class="dashboard-grid">

            <!-- Medical Overview -->

            <div class="card">

                <h2>Today's Medical Overview</h2>

                <p style="color:#64748b; line-height:1.7;">
                    This dashboard provides a quick overview
                    of patient information and today's medical
                    activities.
                </p>

                <br>

                <p style="color:#64748b; line-height:1.7;">
                    All patient information displayed on this
                    prototype is fictional and is intended for
                    demonstration purposes only.
                </p>

            </div>


            <!-- Alerts -->

            <div class="card">

                <h2>Medical Alerts</h2>

                <div class="alert alert-danger">
                    🔴 Patient P-1004 requires attention.
                </div>

                <div class="alert alert-warning">
                    🟠 Patient P-1007 has elevated blood pressure.
                </div>

                <div class="alert alert-info">
                    🔵 3 appointments are coming soon.
                </div>

            </div>

        </section>


        <!-- ================= Patient List ================= -->

        <section class="card">

            <h2>Patient List</h2>

            <div class="table-container">

                <table>

                    <thead>

                        <tr>
                            <th>Patient ID</th>
                            <th>Name</th>
                            <th>Age</th>
                            <th>Gender</th>
                            <th>Status</th>
                        </tr>

                    </thead>


                    <tbody>

                        <tr>
                            <td>P-1001</td>
                            <td>John Smith</td>
                            <td>45</td>
                            <td>Male</td>
                            <td>
                                <span class="status stable">
                                    Stable
                                </span>
                            </td>
                        </tr>


                        <tr>
                            <td>P-1002</td>
                            <td>Emily Johnson</td>
                            <td>52</td>
                            <td>Female</td>
                            <td>
                                <span class="status stable">
                                    Stable
                                </span>
                            </td>
                        </tr>


                        <tr>
                            <td>P-1003</td>
                            <td>Michael Brown</td>
                            <td>67</td>
                            <td>Male</td>
                            <td>
                                <span class="status attention">
                                    Attention
                                </span>
                            </td>
                        </tr>


                        <tr>
                            <td>P-1004</td>
                            <td>Sarah Wilson</td>
                            <td>71</td>
                            <td>Female</td>
                            <td>
                                <span class="status critical">
                                    Critical
                                </span>
                            </td>
                        </tr>


                        <tr>
                            <td>P-1005</td>
                            <td>David Lee</td>
                            <td>38</td>
                            <td>Male</td>
                            <td>
                                <span class="status stable">
                                    Stable
                                </span>
                            </td>
                        </tr>


                        <tr>
                            <td>P-1006</td>
                            <td>Linda Davis</td>
                            <td>59</td>
                            <td>Female</td>
                            <td>
                                <span class="status stable">
                                    Stable
                                </span>
                            </td>
                        </tr>


                        <tr>
                            <td>P-1007</td>
                            <td>Robert Miller</td>
                            <td>63</td>
                            <td>Male</td>
                            <td>
                                <span class="status attention">
                                    Attention
                                </span>
                            </td>
                        </tr>

                    </tbody>

                </table>

            </div>

        </section>

    </main>

</div>

</body>
</html>
