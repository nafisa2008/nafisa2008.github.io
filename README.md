

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ApnaSaath Dashboard</title>

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.css" rel="stylesheet">

<style>
:root {
  --main: #155e63;
  --light: #eaf4f2;
}
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f7f7;
}
.login-screen {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: linear-gradient(135deg, #155e63, #73b9aa);
}
.login-card {
  background: white;
  padding: 35px;
  border-radius: 18px;
  width: 100%;
  max-width: 420px;
  box-shadow: 0 10px 35px #0002;
}
.brand {
  color: var(--main);
  font-weight: bold;
}
#app {
  display: none;
  min-height: 100vh;
}
.sidebar {
  background: var(--main);
  color: white;
  min-height: 100vh;
  padding: 22px 12px;
}
.sidebar .brand {
  color: white;
  font-size: 23px;
  padding: 8px 12px 25px;
  display: block;
}
.side-link {
  display: block;
  color: #eaf4f2;
  text-decoration: none;
  padding: 12px 14px;
  border-radius: 9px;
  margin: 5px 0;
  cursor: pointer;
}
.side-link:hover, .side-link.active {
  background: #ffffff25;
  color: white;
}
.main-area {
  padding: 25px;
}
.topbar {
  background: white;
  padding: 15px 20px;
  border-radius: 12px;
  margin-bottom: 25px;
  box-shadow: 0 2px 10px #00000008;
}
.panel {
  background: white;
  padding: 22px;
  border-radius: 13px;
  box-shadow: 0 2px 12px #00000008;
  margin-bottom: 20px;
}
.stat-card {
  background: white;
  padding: 22px;
  border-radius: 13px;
  box-shadow: 0 2px 12px #00000008;
  height: 100%;
}
.stat-icon {
  font-size: 27px;
  color: var(--main);
}
.btn-main {
  background: var(--main);
  color: white;
}
.btn-main:hover {
  background: #10494d;
  color: white;
}
.page-title {
  color: var(--main);
  font-weight: bold;
}
.small-muted {
  color: #777;
  font-size: 14px;
}
@media(max-width:767px) {
  .sidebar {
    min-height: auto;
    padding: 12px;
  }
  .sidebar .brand {
    padding-bottom: 10px;
  }
  .sidebar nav {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 3px;
  }
  .side-link {
    font-size: 13px;
    padding: 10px;
  }
  .main-area {
    padding: 15px;
  }
}
</style>
</head>

<body>

<!-- LOGIN AND REGISTRATION SCREEN -->
<section class="login-screen" id="loginScreen">
  <div class="login-card">

    <div class="text-center mb-4">
      <h2 class="brand">ApnaSaath ❤️</h2>
      <p class="text-muted">Care That Connects</p>
    </div>

    <div id="loginBox">
      <h4 class="text-center mb-3">Welcome Back!</h4>
      <p class="text-center text-muted">Login to your account</p>

      <form id="loginForm">
        <div class="mb-3">
          <label class="form-label">Email Address</label>
          <input type="email" id="loginEmail" class="form-control" required>
        </div>

        <div class="mb-3">
          <label class="form-label">Password</label>
          <input type="password" id="loginPassword" class="form-control" required>
        </div>

        <button class="btn btn-main w-100" type="submit">Login</button>
      </form>

      <p class="text-center mt-3 mb-0">
        Don't have an account?
        <a href="#" id="showRegister">Create Account</a>
      </p>
    </div>

    <div id="registerBox" style="display:none">
      <h4 class="text-center mb-3">Create Account</h4>

      <form id="registerForm">
        <div class="mb-3">
          <label class="form-label">Full Name</label>
          <input type="text" id="regName" class="form-control" required>
        </div>

        <div class="mb-3">
          <label class="form-label">Email Address</label>
          <input type="email" id="regEmail" class="form-control" required>
        </div>

        <div class="mb-3">
          <label class="form-label">Password</label>
          <input type="password" id="regPassword" class="form-control" minlength="6" required>
        </div>

        <button class="btn btn-main w-100" type="submit">Register</button>
      </form>

      <p class="text-center mt-3 mb-0">
        Already have an account?
        <a href="#" id="showLogin">Login</a>
      </p>
    </div>

    <div id="authMessage" class="mt-3" aria-live="polite"></div>
  </div>
</section>


<!-- MAIN APPLICATION: HIDDEN UNTIL LOGIN -->
<div id="app">
  <div class="container-fluid">
    <div class="row">

      <!-- SIDEBAR -->
      <aside class="col-md-3 col-lg-2 sidebar">
        <span class="brand">ApnaSaath ❤️</span>

        <nav>
          <a class="side-link active" data-page="dashboard">
            <i class="bi bi-grid"></i> Dashboard
          </a>

          <a class="side-link" data-page="personal">
            <i class="bi bi-person"></i> Personal Information
          </a>

          <a class="side-link" data-page="orders">
            <i class="bi bi-bag"></i> My Orders
          </a>

          <a class="side-link" data-page="doctors">
            <i class="bi bi-hospital"></i> Doctors
          </a>

          <a class="side-link" data-page="appointments">
            <i class="bi bi-calendar-check"></i> Appointments
          </a>

          <a class="side-link" data-page="settings">
            <i class="bi bi-gear"></i> Settings
          </a>

          <a class="side-link" id="sidebarLogout">
            <i class="bi bi-box-arrow-left"></i> Logout
          </a>
        </nav>
      </aside>


      <!-- MAIN CONTENT -->
      <main class="col-md-9 col-lg-10 main-area">

        <div class="topbar d-flex justify-content-between align-items-center">
          <div>
            <strong id="topUserName">Welcome!</strong>
            <div class="small-muted">Your personal care dashboard</div>
          </div>
          <span class="badge text-bg-success">Account Active</span>
        </div>

        <div id="pageContent"></div>

      </main>
    </div>
  </div>
</div>


<script>
/* --------------------------------
   DATA AND STORAGE
--------------------------------- */

let users = JSON.parse(localStorage.getItem("apnaUsers")) || [];
let orders = JSON.parse(localStorage.getItem("apnaOrders")) || [];
let appointments = JSON.parse(localStorage.getItem("apnaAppointments")) || [];

let currentEmail = sessionStorage.getItem("apnaCurrentUser") || "";

function saveData() {
  localStorage.setItem("apnaUsers", JSON.stringify(users));
  localStorage.setItem("apnaOrders", JSON.stringify(orders));
  localStorage.setItem("apnaAppointments", JSON.stringify(appointments));
}

function currentUser() {
  return users.find(user => user.email === currentEmail);
}

function safe(value) {
  return String(value ?? "").replace(/[&<>"']/g, char => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#39;"
  })[char]);
}

function message(id, text, type = "success") {
  document.getElementById(id).innerHTML =
    `<div class="alert alert-${type}">${safe(text)}</div>`;
}


/* --------------------------------
   LOGIN / REGISTER SCREEN
--------------------------------- */

document.getElementById("showRegister").onclick = function(e) {
  e.preventDefault();
  document.getElementById("loginBox").style.display = "none";
  document.getElementById("registerBox").style.display = "block";
  document.getElementById("authMessage").innerHTML = "";
};

document.getElementById("showLogin").onclick = function(e) {
  e.preventDefault();
  document.getElementById("registerBox").style.display = "none";
  document.getElementById("loginBox").style.display = "block";
  document.getElementById("authMessage").innerHTML = "";
};


// CREATE ACCOUNT
document.getElementById("registerForm").onsubmit = function(e) {
  e.preventDefault();

  const name = document.getElementById("regName").value.trim();
  const email = document.getElementById("regEmail").value.trim().toLowerCase();
  const password = document.getElementById("regPassword").value;

  if (users.some(user => user.email === email)) {
    message("authMessage", "This email is already registered.", "danger");
    return;
  }

  users.push({
    name,
    email,
    password,
    phone: "",
    address: "",
    age: ""
  });

  saveData();

  this.reset();

  document.getElementById("registerBox").style.display = "none";
  document.getElementById("loginBox").style.display = "block";

  message("authMessage", "Account created! Please login.");
};


// LOGIN
document.getElementById("loginForm").onsubmit = function(e) {
  e.preventDefault();

  const email = document.getElementById("loginEmail").value.trim().toLowerCase();
  const password = document.getElementById("loginPassword").value;

  const user = users.find(
    item => item.email === email && item.password === password
  );

  if (!user) {
    message("authMessage", "Incorrect email or password.", "danger");
    return;
  }

  currentEmail = user.email;
  sessionStorage.setItem("apnaCurrentUser", currentEmail);

  this.reset();
  openDashboard();
};


/* --------------------------------
   OPEN AND CLOSE APPLICATION
--------------------------------- */

function openDashboard() {
  if (!currentUser()) {
    logout();
    return;
  }

  document.getElementById("loginScreen").style.display = "none";
  document.getElementById("app").style.display = "block";

  document.getElementById("topUserName").textContent =
    "Welcome, " + currentUser().name;

  showPage("dashboard");
}

function logout() {
  currentEmail = "";
  sessionStorage.removeItem("apnaCurrentUser");

  document.getElementById("app").style.display = "none";
  document.getElementById("loginScreen").style.display = "flex";

  document.getElementById("loginBox").style.display = "block";
  document.getElementById("registerBox").style.display = "none";
  document.getElementById("authMessage").innerHTML = "";
}

document.getElementById("sidebarLogout").onclick = logout;


/* --------------------------------
   SIDEBAR NAVIGATION
--------------------------------- */

document.querySelectorAll(".side-link[data-page]").forEach(link => {
  link.addEventListener("click", function() {
    showPage(this.dataset.page);
  });
});

function showPage(page) {
  document.querySelectorAll(".side-link[data-page]").forEach(link => {
    link.classList.toggle("active", link.dataset.page === page);
  });

  const pages = {
    dashboard: dashboardPage,
    personal: personalPage,
    orders: ordersPage,
    doctors: doctorsPage,
    appointments: appointmentsPage,
    settings: settingsPage
  };

  document.getElementById("pageContent").innerHTML =
    pages[page] ? pages[page]() : dashboardPage();
}


/* --------------------------------
   DASHBOARD PAGE
--------------------------------- */

function dashboardPage() {
  const user = currentUser();
  const myOrders = orders.filter(order => order.email === currentEmail);
  const myAppointments = appointments.filter(item => item.email === currentEmail);

  return `
    <h2 class="page-title mb-1">Dashboard</h2>
    <p class="text-muted">Hello ${safe(user.name)}, we're happy to have you here!</p>

    <div class="row g-3 mt-2">
      <div class="col-sm-6 col-xl-4">
        <div class="stat-card">
          <div class="stat-icon"><i class="bi bi-bag-heart"></i></div>
          <h3>${myOrders.length}</h3>
          <p class="mb-0">My Orders</p>
        </div>
      </div>

      <div class="col-sm-6 col-xl-4">
        <div class="stat-card">
          <div class="stat-icon"><i class="bi bi-calendar-check"></i></div>
          <h3>${myAppointments.length}</h3>
          <p class="mb-0">Appointments</p>
        </div>
      </div>

      <div class="col-sm-6 col-xl-4">
        <div class="stat-card">
          <div class="stat-icon"><i class="bi bi-person-heart"></i></div>
          <h3>Active</h3>
          <p class="mb-0">Your Account</p>
        </div>
      </div>
    </div>

    <div class="panel mt-4">
      <h5>Personal Information</h5>
      <p><strong>Name:</strong> ${safe(user.name)}</p>
      <p><strong>Email:</strong> ${safe(user.email)}</p>
      <p><strong>Phone:</strong> ${safe(user.phone || "Not added")}</p>
      <button class="btn btn-main" onclick="showPage('personal')">
        View My Profile
      </button>
    </div>

    <div class="panel">
      <h5>Quick Actions</h5>
      <button class="btn btn-main me-2 mb-2" onclick="showPage('orders')">
        <i class="bi bi-bag"></i> Place an Order
      </button>
      <button class="btn btn-outline-success mb-2" onclick="showPage('doctors')">
        <i class="bi bi-hospital"></i> Find a Doctor
      </button>
    </div>
  `;
}


/* --------------------------------
   PERSONAL INFORMATION PAGE
--------------------------------- */

function personalPage() {
  const user = currentUser();

  return `
    <h2 class="page-title">Personal Information</h2>
    <p class="text-muted">View and update your personal details.</p>

    <div class="panel">
      <form id="profileForm">

        <div class="mb-3">
          <label class="form-label">Full Name</label>
          <input class="form-control" id="profileName"
            value="${safe(user.name)}" required>
        </div>

        <div class="mb-3">
          <label class="form-label">Email Address</label>
          <input class="form-control" value="${safe(user.email)}" disabled>
        </div>

        <div class="mb-3">
          <label class="form-label">Phone Number</label>
          <input class="form-control" id="profilePhone"
            value="${safe(user.phone)}" placeholder="Enter phone number">
        </div>

        <div class="mb-3">
          <label class="form-label">Age</label>
          <input type="number" class="form-control" id="profileAge"
            value="${safe(user.age)}" min="1" max="120">
        </div>

        <div class="mb-3">
          <label class="form-label">Address</label>
          <textarea class="form-control" id="profileAddress"
            rows="3">${safe(user.address)}</textarea>
        </div>

        <button class="btn btn-main">Save Changes</button>
      </form>

      <div id="profileMessage" class="mt-3"></div>
    </div>
  `;
}


/* SAVE PROFILE */
document.addEventListener("submit", function(e) {
  if (e.target.id !== "profileForm") return;

  e.preventDefault();

  const user = currentUser();

  user.name = document.getElementById("profileName").value.trim();
  user.phone = document.getElementById("profilePhone").value.trim();
  user.age = document.getElementById("profileAge").value;
  user.address = document.getElementById("profileAddress").value.trim();

  saveData();

  document.getElementById("topUserName").textContent =
    "Welcome, " + user.name;

  message("profileMessage", "Your details have been updated!");
});


/* --------------------------------
   ORDERS PAGE
--------------------------------- */

function ordersPage() {
  const myOrders = orders.filter(order => order.email === currentEmail);

  let cards = myOrders.map(order => `
    <div class="panel">
      <h5>${safe(order.service)}</h5>
      <p class="mb-1">Date: ${safe(order.date)}</p>
      <p class="mb-2">Address: ${safe(order.address)}</p>
      <span class="badge bg-warning text-dark">${safe(order.status)}</span>
      <button class="btn btn-sm btn-outline-danger ms-2"
        onclick="cancelOrder(${Number(order.id)})">Cancel</button>
    </div>
  `).join("");

  return `
    <h2 class="page-title">My Orders</h2>
    <p class="text-muted">Order everyday assistance and view your requests.</p>

    <div class="panel">
      <h5>Place a New Order</h5>

      <form id="orderForm">
        <div class="mb-3">
          <label class="form-label">Choose Service</label>
          <select id="orderService" class="form-select" required>
            <option value="">Select a service</option>
            <option>Grocery Shopping</option>
            <option>Medicine Pickup</option>
            <option>Home Assistance</option>
            <option>Companionship</option>
            <option>Appointment Support</option>
          </select>
        </div>

        <div class="mb-3">
          <label class="form-label">Preferred Date</label>
          <input type="date" id="orderDate" class="form-control" required>
        </div>

        <div class="mb-3">
          <label class="form-label">Address</label>
          <input type="text" id="orderAddress" class="form-control" required>
        </div>

        <button class="btn btn-main">Submit Order</button>
      </form>

      <div id="orderMessage" class="mt-3"></div>
    </div>

    <h5 class="mt-4 mb-3">Your Previous Orders</h5>
    ${cards || '<div class="panel">No orders yet.</div>'}
  `;
}


/* SUBMIT ORDER */
document.addEventListener("submit", function(e) {
  if (e.target.id !== "orderForm") return;

  e.preventDefault();

  orders.push({
    id: Date.now(),
    email: currentEmail,
    service: document.getElementById("orderService").value,
    date: document.getElementById("orderDate").value,
    address: document.getElementById("orderAddress").value.trim(),
    status: "Pending"
  });

  saveData();
  showPage("orders");
});


/* CANCEL ORDER */
function cancelOrder(id) {
  if (!confirm("Do you want to cancel this order?")) return;

  orders = orders.filter(order =>
    !(order.id === id && order.email === currentEmail)
  );

  saveData();
  showPage("orders");
}


/* --------------------------------
   DOCTORS PAGE
--------------------------------- */

function doctorsPage() {
  const doctors = [
    {
      name: "Dr. Ananya Sharma",
      specialty: "General Physician",
      time: "Monday - Friday"
    },
    {
      name: "Dr. Rahul Verma",
      specialty: "Heart Specialist",
      time: "Tuesday - Saturday"
    },
    {
      name: "Dr. Priya Mehta",
      specialty: "Elder Care Specialist",
      time: "Monday - Saturday"
    }
  ];

  return `
    <h2 class="page-title">Doctors</h2>
    <p class="text-muted">Explore the sample doctor directory.</p>

    <div class="row g-3">
      ${doctors.map((doctor, index) => `
        <div class="col-md-6 col-xl-4">
          <div class="panel h-100 text-center">
            <div class="stat-icon"><i class="bi bi-person-badge"></i></div>
            <h5 class="mt-2">${doctor.name}</h5>
            <p>${doctor.specialty}</p>
            <p class="small-muted">${doctor.time}</p>
            <button class="btn btn-main"
              onclick="bookAppointment(${index})">
              Book Appointment
            </button>
          </div>
        </div>
      `).join("")}
    </div>
  `;
}


/* --------------------------------
   APPOINTMENTS PAGE
--------------------------------- */

function appointmentsPage() {
  const mine = appointments.filter(item => item.email === currentEmail);

  return `
    <h2 class="page-title">My Appointments</h2>
    <p class="text-muted">Your doctor appointment requests.</p>

    ${mine.map(item => `
      <div class="panel">
        <h5>${safe(item.doctor)}</h5>
        <p class="mb-1">Date: ${safe(item.date)}</p>
        <span class="badge bg-info text-dark">${safe(item.status)}</span>
      </div>
    `).join("") || '<div class="panel">No appointments booked yet.</div>'}
  `;
}


function bookAppointment(index) {
  const doctors = [
    "Dr. Ananya Sharma",
    "Dr. Rahul Verma",
    "Dr. Priya Mehta"
  ];

  const date = prompt("Enter your preferred appointment date (YYYY-MM-DD):");

  if (!date) return;

  if (!/^\d{4}-\d{2}-\d{2}$/.test(date) ||
      Number.isNaN(Date.parse(date)) ||
      date < new Date().toISOString().split("T")[0]) {
    alert("Please enter a valid future date in YYYY-MM-DD format.");
    return;
  }

  appointments.push({
    id: Date.now(),
    email: currentEmail,
    doctor: doctors[index],
    date: date,
    status: "Requested"
  });

  saveData();
  alert("Appointment request saved!");
  showPage("appointments");
}


/* --------------------------------
   SETTINGS PAGE
--------------------------------- */

function settingsPage() {
  return `
    <h2 class="page-title">Settings</h2>

    <div class="panel">
      <h5>Account Settings</h5>
      <p>Manage your ApnaSaath account.</p>
      <button class="btn btn-outline-danger" onclick="logout()">
        Logout from Account
      </button>
    </div>

    <div class="panel">
      <h5>About ApnaSaath</h5>
      <p>ApnaSaath provides a simple platform for elderly care,
      daily assistance and companionship.</p>
      <p class="mb-0"><strong>Care That Connects ❤️</strong></p>
    </div>
  `;
}


/* --------------------------------
   STARTUP
--------------------------------- */

// Always check that the saved login belongs to an existing account.
if (currentEmail && currentUser()) {
  openDashboard();
} else {
  currentEmail = "";
  sessionStorage.removeItem("apnaCurrentUser");
  document.getElementById("loginScreen").style.display = "flex";
}
</script>

</body>
</html>
