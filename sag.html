<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Healthcare Management System</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #2193b0, #6dd5ed);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .tabs {
            display: flex;
            background: #f5f5f5;
            border-bottom: 2px solid #ddd;
        }

        .tab {
            flex: 1;
            padding: 15px;
            text-align: center;
            cursor: pointer;
            background: #f5f5f5;
            border: none;
            font-size: 16px;
            font-weight: 600;
            transition: all 0.3s;
        }

        .tab:hover {
            background: #e0e0e0;
        }

        .tab.active {
            background: white;
            color: #2193b0;
            border-bottom: 3px solid #2193b0;
        }

        .content {
            padding: 30px;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
            animation: fadeIn 0.5s;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 600;
            color: #333;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 14px;
            transition: border 0.3s;
        }

        .form-group input:focus,
        .form-group select:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #2193b0;
        }

        .form-group textarea {
            resize: vertical;
            min-height: 80px;
        }

        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .btn {
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
        }

        .btn-primary {
            background: linear-gradient(135deg, #2193b0, #6dd5ed);
            color: white;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(33, 147, 176, 0.4);
        }

        .btn-success {
            background: #28a745;
            color: white;
        }

        .btn-danger {
            background: #dc3545;
            color: white;
        }

        .btn-warning {
            background: #ffc107;
            color: #333;
        }

        .table-container {
            overflow-x: auto;
            margin-top: 20px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
        }

        th {
            background: linear-gradient(135deg, #2193b0, #6dd5ed);
            color: white;
            padding: 15px;
            text-align: left;
            font-weight: 600;
        }

        td {
            padding: 12px 15px;
            border-bottom: 1px solid #ddd;
        }

        tr:hover {
            background: #f5f5f5;
        }

        .action-buttons {
            display: flex;
            gap: 5px;
        }

        .action-buttons button {
            padding: 6px 12px;
            font-size: 12px;
        }

        .alert {
            padding: 15px;
            margin-bottom: 20px;
            border-radius: 8px;
            font-weight: 600;
        }

        .alert-success {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .alert-error {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .search-box {
            margin-bottom: 20px;
        }

        .search-box input {
            width: 100%;
            padding: 12px;
            border: 2px solid #ddd;
            border-radius: 8px;
            font-size: 14px;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
        }

        .modal-content {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 30px;
            border-radius: 15px;
            max-width: 800px;
            max-height: 90vh;
            overflow-y: auto;
            width: 90%;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
        }

        .modal-header h2 {
            color: #2193b0;
        }

        .close {
            font-size: 30px;
            cursor: pointer;
            color: #999;
        }

        .close:hover {
            color: #333;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .stat-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 25px;
            border-radius: 10px;
            text-align: center;
        }

        .stat-card h3 {
            font-size: 2em;
            margin-bottom: 10px;
        }

        .stat-card p {
            font-size: 1.1em;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🏥 Healthcare Management System</h1>
            <p>Comprehensive Patient Care & Records Management</p>
        </div>

        <div class="tabs">
            <button class="tab active" onclick="showTab('dashboard')">Dashboard</button>
            <button class="tab" onclick="showTab('add')">Add Patient</button>
            <button class="tab" onclick="showTab('patients')">View Patients</button>
        </div>

        <div class="content">
            <!-- Dashboard Tab -->
            <div id="dashboard" class="tab-content active">
                <h2>Dashboard Overview</h2>
                <div class="stats">
                    <div class="stat-card">
                        <h3 id="totalPatients">0</h3>
                        <p>Total Patients</p>
                    </div>
                    <div class="stat-card">
                        <h3 id="activePatients">0</h3>
                        <p>Active Patients</p>
                    </div>
                    <div class="stat-card">
                        <h3 id="upcomingAppointments">0</h3>
                        <p>Upcoming Appointments</p>
                    </div>
                </div>
            </div>

            <!-- Add Patient Tab -->
            <div id="add" class="tab-content">
                <h2>Add New Patient</h2>
                <div id="addMessage"></div>
                <form id="addPatientForm">
                    <div class="form-row">
                        <div class="form-group">
                            <label>First Name *</label>
                            <input type="text" name="first_name" required>
                        </div>
                        <div class="form-group">
                            <label>Last Name *</label>
                            <input type="text" name="last_name" required>
                        </div>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label>Date of Birth *</label>
                            <input type="date" name="date_of_birth" required>
                        </div>
                        <div class="form-group">
                            <label>Gender *</label>
                            <select name="gender" required>
                                <option value="">Select Gender</option>
                                <option value="Male">Male</option>
                                <option value="Female">Female</option>
                                <option value="Other">Other</option>
                            </select>
                        </div>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label>Blood Group</label>
                            <select name="blood_group">
                                <option value="">Select Blood Group</option>
                                <option value="A+">A+</option>
                                <option value="A-">A-</option>
                                <option value="B+">B+</option>
                                <option value="B-">B-</option>
                                <option value="AB+">AB+</option>
                                <option value="AB-">AB-</option>
                                <option value="O+">O+</option>
                                <option value="O-">O-</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Phone Number</label>
                            <input type="tel" name="phone_number">
                        </div>
                    </div>

                    <div class="form-group">
                        <label>Email</label>
                        <input type="email" name="email">
                    </div>

                    <div class="form-group">
                        <label>Address</label>
                        <textarea name="address"></textarea>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label>City</label>
                            <input type="text" name="city">
                        </div>
                        <div class="form-group">
                            <label>State</label>
                            <input type="text" name="state">
                        </div>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label>Postal Code</label>
                            <input type="text" name="postal_code">
                        </div>
                        <div class="form-group">
                            <label>Emergency Contact Name</label>
                            <input type="text" name="emergency_contact_name">
                        </div>
                    </div>

                    <div class="form-group">
                        <label>Emergency Contact Phone</label>
                        <input type="tel" name="emergency_contact_phone">
                    </div>

                    <div class="form-group">
                        <label>Medical History</label>
                        <textarea name="medical_history"></textarea>
                    </div>

                    <div class="form-group">
                        <label>Allergies</label>
                        <textarea name="allergies"></textarea>
                    </div>

                    <div class="form-group">
                        <label>Current Medications</label>
                        <textarea name="current_medications"></textarea>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label>Insurance Provider</label>
                            <input type="text" name="insurance_provider">
                        </div>
                        <div class="form-group">
                            <label>Insurance Policy Number</label>
                            <input type="text" name="insurance_policy_number">
                        </div>
                    </div>

                    <div class="form-row">
                        <div class="form-group">
                            <label>Primary Physician</label>
                            <input type="text" name="primary_physician">
                        </div>
                        <div class="form-group">
                            <label>Next Appointment Date</label>
                            <input type="datetime-local" name="next_appointment_date">
                        </div>
                    </div>

                    <button type="submit" class="btn btn-primary">Add Patient</button>
                </form>
            </div>

            <!-- View Patients Tab -->
            <div id="patients" class="tab-content">
                <h2>Patient Records</h2>
                <div class="search-box">
                    <input type="text" id="searchInput" placeholder="Search by name, email, or phone..." onkeyup="searchPatients()">
                </div>
                <div id="patientMessage"></div>
                <div class="table-container">
                    <table id="patientTable">
                        <thead>
                            <tr>
                                <th>ID</th>
                                <th>Name</th>
                                <th>DOB</th>
                                <th>Gender</th>
                                <th>Blood Group</th>
                                <th>Phone</th>
                                <th>Email</th>
                                <th>Actions</th>
                            </tr>
                        </thead>
                        <tbody id="patientTableBody">
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <!-- View Patient Modal -->
    <div id="viewModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Patient Details</h2>
                <span class="close" onclick="closeModal()">&times;</span>
            </div>
            <div id="patientDetails"></div>
        </div>
    </div>

    <!-- Edit Patient Modal -->
    <div id="editModal" class="modal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Edit Patient</h2>
                <span class="close" onclick="closeEditModal()">&times;</span>
            </div>
            <div id="editMessage"></div>
            <form id="editPatientForm"></form>
        </div>
    </div>

    <script>
        // Tab switching
        function showTab(tabName) {
            const tabs = document.querySelectorAll('.tab');
            const contents = document.querySelectorAll('.tab-content');
            
            tabs.forEach(tab => tab.classList.remove('active'));
            contents.forEach(content => content.classList.remove('active'));
            
            event.target.classList.add('active');
            document.getElementById(tabName).classList.add('active');
            
            if (tabName === 'patients') {
                loadPatients();
            } else if (tabName === 'dashboard') {
                loadDashboard();
            }
        }

        // Load dashboard stats
        function loadDashboard() {
            fetch('api.php?action=dashboard')
                .then(response => response.json())
                .then(data => {
                    if (data.success) {
                        document.getElementById('totalPatients').textContent = data.data.total_patients;
                        document.getElementById('activePatients').textContent = data.data.active_patients;
                        document.getElementById('upcomingAppointments').textContent = data.data.upcoming_appointments;
                    }
                });
        }

        // Add patient form submission
        document.getElementById('addPatientForm').addEventListener('submit', function(e) {
            e.preventDefault();
            const formData = new FormData(this);
            
            fetch('api.php?action=add', {
                method: 'POST',
                body: formData
            })
            .then(response => response.json())
            .then(data => {
                const messageDiv = document.getElementById('addMessage');
                if (data.success) {
                    messageDiv.innerHTML = '<div class="alert alert-success">Patient added successfully!</div>';
                    this.reset();
                    setTimeout(() => messageDiv.innerHTML = '', 3000);
                } else {
                    messageDiv.innerHTML = '<div class="alert alert-error">' + data.message + '</div>';
                }
            });
        });

        // Load all patients
        function loadPatients() {
            fetch('api.php?action=list')
                .then(response => response.json())
                .then(data => {
                    const tbody = document.getElementById('patientTableBody');
                    tbody.innerHTML = '';
                    
                    if (data.success && data.data.length > 0) {
                        data.data.forEach(patient => {
                            const row = `
                                <tr>
                                    <td>${patient.patient_id}</td>
                                    <td>${patient.first_name} ${patient.last_name}</td>
                                    <td>${patient.date_of_birth}</td>
                                    <td>${patient.gender}</td>
                                    <td>${patient.blood_group || 'N/A'}</td>
                                    <td>${patient.phone_number || 'N/A'}</td>
                                    <td>${patient.email || 'N/A'}</td>
                                    <td class="action-buttons">
                                        <button class="btn btn-primary" onclick="viewPatient(${patient.patient_id})">View</button>
                                        <button class="btn btn-warning" onclick="editPatient(${patient.patient_id})">Edit</button>
                                        <button class="btn btn-danger" onclick="deletePatient(${patient.patient_id})">Delete</button>
                                    </td>
                                </tr>
                            `;
                            tbody.innerHTML += row;
                        });
                    } else {
                        tbody.innerHTML = '<tr><td colspan="8" style="text-align:center;">No patients found</td></tr>';
                    }
                });
        }

        // Search patients
        function searchPatients() {
            const searchTerm = document.getElementById('searchInput').value;
            
            fetch(`api.php?action=search&term=${encodeURIComponent(searchTerm)}`)
                .then(response => response.json())
                .then(data => {
                    const tbody = document.getElementById('patientTableBody');
                    tbody.innerHTML = '';
                    
                    if (data.success && data.data.length > 0) {
                        data.data.forEach(patient => {
                            const row = `
                                <tr>
                                    <td>${patient.patient_id}</td>
                                    <td>${patient.first_name} ${patient.last_name}</td>
                                    <td>${patient.date_of_birth}</td>
                                    <td>${patient.gender}</td>
                                    <td>${patient.blood_group || 'N/A'}</td>
                                    <td>${patient.phone_number || 'N/A'}</td>
                                    <td>${patient.email || 'N/A'}</td>
                                    <td class="action-buttons">
                                        <button class="btn btn-primary" onclick="viewPatient(${patient.patient_id})">View</button>
                                        <button class="btn btn-warning" onclick="editPatient(${patient.patient_id})">Edit</button>
                                        <button class="btn btn-danger" onclick="deletePatient(${patient.patient_id})">Delete</button>
                                    </td>
                                </tr>
                            `;
                            tbody.innerHTML += row;
                        });
                    } else {
                        tbody.innerHTML = '<tr><td colspan="8" style="text-align:center;">No patients found</td></tr>';
                    }
                });
        }

        // View patient details
        function viewPatient(id) {
            fetch(`api.php?action=view&id=${id}`)
                .then(response => response.json())
                .then(data => {
                    if (data.success) {
                        const patient = data.data;
                        const details = `
                            <div style="line-height: 2;">
                                <p><strong>Patient ID:</strong> ${patient.patient_id}</p>
                                <p><strong>Name:</strong> ${patient.first_name} ${patient.last_name}</p>
                                <p><strong>Date of Birth:</strong> ${patient.date_of_birth}</p>
                                <p><strong>Gender:</strong> ${patient.gender}</p>
                                <p><strong>Blood Group:</strong> ${patient.blood_group || 'N/A'}</p>
                                <p><strong>Phone:</strong> ${patient.phone_number || 'N/A'}</p>
                                <p><strong>Email:</strong> ${patient.email || 'N/A'}</p>
                                <p><strong>Address:</strong> ${patient.address || 'N/A'}</p>
                                <p><strong>City:</strong> ${patient.city || 'N/A'}</p>
                                <p><strong>State:</strong> ${patient.state || 'N/A'}</p>
                                <p><strong>Postal Code:</strong> ${patient.postal_code || 'N/A'}</p>
                                <p><strong>Emergency Contact:</strong> ${patient.emergency_contact_name || 'N/A'} (${patient.emergency_contact_phone || 'N/A'})</p>
                                <p><strong>Medical History:</strong> ${patient.medical_history || 'N/A'}</p>
                                <p><strong>Allergies:</strong> ${patient.allergies || 'N/A'}</p>
                                <p><strong>Current Medications:</strong> ${patient.current_medications || 'N/A'}</p>
                                <p><strong>Insurance Provider:</strong> ${patient.insurance_provider || 'N/A'}</p>
                                <p><strong>Insurance Policy:</strong> ${patient.insurance_policy_number || 'N/A'}</p>
                                <p><strong>Primary Physician:</strong> ${patient.primary_physician || 'N/A'}</p>
                                <p><strong>Last Visit:</strong> ${patient.last_visit_date || 'N/A'}</p>
                                <p><strong>Next Appointment:</strong> ${patient.next_appointment_date || 'N/A'}</p>
                            </div>
                        `;
                        document.getElementById('patientDetails').innerHTML = details;
                        document.getElementById('viewModal').style.display = 'block';
                    }
                });
        }

        // Edit patient
        function editPatient(id) {
            fetch(`api.php?action=view&id=${id}`)
                .then(response => response.json())
                .then(data => {
                    if (data.success) {
                        const patient = data.data;
                        const form = document.getElementById('editPatientForm');
                        form.innerHTML = `
                            <input type="hidden" name="patient_id" value="${patient.patient_id}">
                            <div class="form-row">
                                <div class="form-group">
                                    <label>First Name *</label>
                                    <input type="text" name="first_name" value="${patient.first_name}" required>
                                </div>
                                <div class="form-group">
                                    <label>Last Name *</label>
                                    <input type="text" name="last_name" value="${patient.last_name}" required>
                                </div>
                            </div>
                            <div class="form-row">
                                <div class="form-group">
                                    <label>Phone Number</label>
                                    <input type="tel" name="phone_number" value="${patient.phone_number || ''}">
                                </div>
                                <div class="form-group">
                                    <label>Email</label>
                                    <input type="email" name="email" value="${patient.email || ''}">
                                </div>
                            </div>
                            <div class="form-group">
                                <label>Primary Physician</label>
                                <input type="text" name="primary_physician" value="${patient.primary_physician || ''}">
                            </div>
                            <button type="submit" class="btn btn-success">Update Patient</button>
                        `;
                        
                        form.onsubmit = function(e) {
                            e.preventDefault();
                            const formData = new FormData(this);
                            
                            fetch('api.php?action=update', {
                                method: 'POST',
                                body: formData
                            })
                            .then(response => response.json())
                            .then(data => {
                                const messageDiv = document.getElementById('editMessage');
                                if (data.success) {
                                    messageDiv.innerHTML = '<div class="alert alert-success">Patient updated successfully!</div>';
                                    setTimeout(() => {
                                        closeEditModal();
                                        loadPatients();
                                    }, 1500);
                                } else {
                                    messageDiv.innerHTML = '<div class="alert alert-error">' + data.message + '</div>';
                                }
                            });
                        };
                        
                        document.getElementById('editModal').style.display = 'block';
                    }
                });
        }

        // Delete patient
        function deletePatient(id) {
            if (confirm('Are you sure you want to delete this patient?')) {
                fetch(`api.php?action=delete&id=${id}`, {
                    method: 'POST'
                })
                .then(response => response.json())
                .then(data => {
                    const messageDiv = document.getElementById('patientMessage');
                    if (data.success) {
                        messageDiv.innerHTML = '<div class="alert alert-success">Patient deleted successfully!</div>';
                        loadPatients();
                        setTimeout(() => messageDiv.innerHTML = '', 3000);
                    } else {
                        messageDiv.innerHTML = '<div class="alert alert-error">' + data.message + '</div>';
                    }
                });
            }
        }

        // Close modals
        function closeModal() {
            document.getElementById('viewModal').style.display = 'none';
        }

        function closeEditModal() {
            document.getElementById('editModal').style.display = 'none';
            document.getElementById('editMessage').innerHTML = '';
        }

        // Close modal when clicking outside
        window.onclick = function(event) {
            const viewModal = document.getElementById('viewModal');
            const editModal = document.getElementById('editModal');
            if (event.target == viewModal) {
                closeModal();
            }
            if (event.target == editModal) {
                closeEditModal();
            }
        }

        // Load dashboard on page load
        loadDashboard();
    </script>
</body>
</html>