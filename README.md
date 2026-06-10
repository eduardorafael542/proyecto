# proyecto
para la escuela de titere
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Escuela de Títeres del Estado Anzoátegui - Panel Cloud</title>
    <style>
        :root {
            --bg-color: #0b0b0b;
            --card-bg: #161616;
            --primary-color: #b81424;
            --primary-hover: #e51b31;
            --text-color: #ffffff;
            --text-muted: #aaaaaa;
            --border-color: #333333;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        /* Pantalla de Login */
        .login-container {
            max-width: 450px;
            width: 90%;
            margin: auto;
            background-color: var(--card-bg);
            padding: 30px;
            border-radius: 8px;
            border: 1px solid var(--primary-color);
            box-shadow: 0 4px 15px rgba(184, 20, 36, 0.2);
            text-align: center;
        }

        .logo-placeholder {
            width: 100%;
            max-height: 120px;
            object-fit: contain;
            margin-bottom: 20px;
            background-color: #000;
            padding: 10px;
            border-radius: 4px;
        }

        .role-selector {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-bottom: 20px;
            background: #000;
            padding: 5px;
            border-radius: 6px;
        }

        .role-btn {
            flex: 1;
            padding: 10px;
            background: transparent;
            border: none;
            color: var(--text-muted);
            cursor: pointer;
            font-weight: bold;
            border-radius: 4px;
            transition: 0.3s;
        }

        .role-btn.active {
            background-color: var(--primary-color);
            color: white;
        }

        .form-group {
            margin-bottom: 15px;
            text-align: left;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            color: var(--text-muted);
            font-size: 14px;
        }

        .form-control {
            width: 100%;
            padding: 10px;
            background-color: #000;
            border: 1px solid var(--border-color);
            border-radius: 4px;
            color: white;
            font-size: 16px;
        }

        .form-control:focus {
            outline: none;
            border-color: var(--primary-color);
        }

        .btn-submit {
            width: 100%;
            padding: 12px;
            background-color: var(--primary-color);
            color: white;
            border: none;
            border-radius: 4px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
        }

        .btn-submit:hover {
            background-color: var(--primary-hover);
        }

        .error-msg {
            color: var(--primary-hover);
            margin-top: 10px;
            font-size: 14px;
            display: none;
        }

        /* Dashboard Principal */
        .dashboard {
            display: none;
            flex-direction: column;
            flex: 1;
        }

        header {
            background-color: var(--card-bg);
            border-bottom: 2px solid var(--primary-color);
            padding: 15px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .header-info h2 {
            font-size: 18px;
            color: var(--primary-hover);
        }

        .btn-logout {
            padding: 8px 15px;
            background-color: transparent;
            border: 1px solid var(--primary-color);
            color: white;
            cursor: pointer;
            border-radius: 4px;
        }

        .btn-logout:hover {
            background-color: var(--primary-color);
        }

        .main-content {
            padding: 30px 5%;
            display: flex;
            flex-direction: column;
            gap: 30px;
        }

        /* Sección de Áreas */
        .areas-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 20px;
        }

        .area-card {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 6px;
            padding: 20px;
            text-align: center;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            transition: 0.3s;
        }

        .area-card:hover {
            border-color: var(--primary-color);
            transform: translateY(-2px);
        }

        .area-card h3 {
            color: var(--primary-hover);
            margin-bottom: 10px;
            font-size: 18px;
        }

        .area-card p {
            font-size: 13px;
            color: var(--text-muted);
            margin-bottom: 15px;
            flex-grow: 1;
        }

        /* Sección de Estadísticas y Formularios */
        .workspace-layout {
            display: grid;
            grid-template-columns: 2fr 1fr;
            gap: 20px;
        }

        @media (max-width: 900px) {
            .workspace-layout { grid-template-columns: 1fr; }
        }

        .panel {
            background-color: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 6px;
            padding: 20px;
        }

        .panel h3 {
            border-bottom: 1px solid var(--primary-color);
            padding-bottom: 10px;
            margin-bottom: 15px;
            color: var(--primary-hover);
        }

        /* Tablas */
        .table-container {
            overflow-x: auto;
            margin-top: 15px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            text-align: left;
            font-size: 14px;
        }

        th, td {
            padding: 12px;
            border-bottom: 1px solid var(--border-color);
        }

        th {
            background-color: #000;
            color: var(--primary-hover);
        }

        .btn-delete {
            background-color: #7a0c14;
            color: white;
            border: none;
            padding: 5px 10px;
            border-radius: 4px;
            cursor: pointer;
        }

        .btn-delete:hover {
            background-color: var(--primary-hover);
        }

        .badge-area {
            background-color: #333;
            padding: 2px 6px;
            border-radius: 4px;
            font-size: 11px;
            color: #fff;
            display: inline-block;
        }
    </style>

    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/8.10.1/firebase-database.js"></script>
</head>
<body>

    <div id="loginSection" class="login-container">
        <img class="logo-placeholder" src="https://images.unsplash.com/photo-1534447677768-be436bb09401?w=400" alt="Logo Escuela" onerror="this.style.display='none';">
        <h2 style="margin-bottom: 15px; font-size: 20px; color: var(--primary-hover);">CONTROL DE INSCRIPCIONES (NUBE)</h2>
        
        <div class="role-selector">
            <button type="button" id="btnRoleAdmin" class="role-btn active" onclick="setRole('admin')">ADMINISTRADOR</button>
            <button type="button" id="btnRoleTrabajador" class="role-btn" onclick="setRole('trabajador')">TRABAJADOR</button>
        </div>

        <form id="loginForm" onsubmit="handleLogin(event)">
            <div class="form-group">
                <label for="username">Usuario</label>
                <input type="text" id="username" class="form-control" required autocomplete="off">
            </div>
            <div class="form-group">
                <label for="password">Contraseña</label>
                <input type="password" id="password" class="form-control" required>
            </div>
            <button type="submit" class="btn-submit">Ingresar al Sistema</button>
            <div id="loginError" class="error-msg">Datos incorrectos. Intente nuevamente.</div>
        </form>
    </div>

    <div id="dashboardSection" class="dashboard">
        <header>
            <div class="header-info">
                <h1 style="font-size: 22px; font-weight: bold;">Escuela de Títeres del Estado Anzoátegui</h1>
                <h2>Sesión: <span id="displayUser" style="color: white; text-transform: capitalize;"></span></h2>
            </div>
            <button class="btn-logout" onclick="handleLogout()">Cerrar Sesión</button>
        </header>

        <div class="main-content">
            
            <div>
                <h2 style="margin-bottom: 15px; color: var(--primary-hover); font-size: 20px;">Áreas de Formación</h2>
                <div class="areas-grid">
                    <div class="area-card">
                        <h3>Teatro de Títeres</h3>
                        <p>Desarrollo de habilidades de manipulación, construcción de personajes y puesta en escena teatral con títeres.</p>
                        <button class="btn-submit" style="padding: 6px;" onclick="openInscription('Teatro de Títeres')">Inscribir aquí</button>
                    </div>
                    <div class="area-card">
                        <h3>Artes Plásticas</h3>
                        <p>Espacio para la creación tridimensional, escultura básica, manualidades y el uso formativo de materiales diversos.</p>
                        <button class="btn-submit" style="padding: 6px;" onclick="openInscription('Artes Plásticas')">Inscribir aquí</button>
                    </div>
                    <div class="area-card">
                        <h3>Creatividad Infantil</h3>
                        <p>Estimulación temprana a través de juegos lúdicos, dinámicas grupales y dinámicas artísticas integradas.</p>
                        <button class="btn-submit" style="padding: 6px;" onclick="openInscription('Creatividad Infantil')">Inscribir aquí</button>
                    </div>
                    <div class="area-card">
                        <h3>Dibujo y Pintura</h3>
                        <p>Enfoque en técnicas de color, perspectiva, trazo libre y estudio de formas para niños y jóvenes.</p>
                        <button class="btn-submit" style="padding: 6px;" onclick="openInscription('Dibujo y Pintura')">Inscribir aquí</button>
                    </div>
                    <div class="area-card">
                        <h3>Expresión Corporal</h3>
                        <p>Manejo del espacio físico, lenguaje no verbal, actuación básica y desenvolvimiento escénico seguro.</p>
                        <button class="btn-submit" style="padding: 6px;" onclick="openInscription('Expresión Corporal')">Inscribir aquí</button>
                    </div>
                </div>
            </div>

            <div class="workspace-layout">
                
                <div class="panel">
                    <div id="inscriptionFormWrapper" style="display: none; margin-bottom: 25px;">
                        <h3 id="formTitle">Formulario de Inscripción</h3>
                        <form id="inscriptionForm" onsubmit="saveInscription(event)">
                            <input type="hidden" id="selectedArea">
                            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 15px;">
                                <div class="form-group">
                                    <label>Nombre del Representante</label>
                                    <input type="text" id="repName" class="form-control" required>
                                </div>
                                <div class="form-group">
                                    <label>Cédula del Representante</label>
                                    <input type="text" id="repCedula" class="form-control" required>
                                </div>
                            </div>
                            <div class="form-group">
                                <label>Número de Contacto</label>
                                <input type="text" id="repPhone" class="form-control" required>
                            </div>
                            <div style="display: grid; grid-template-columns: 2fr 1fr; gap: 15px;">
                                <div class="form-group">
                                    <label>Nombre del Niño / Niña</label>
                                    <input type="text" id="childName" class="form-control" required>
                                </div>
                                <div class="form-group">
                                    <label>Edad</label>
                                    <input type="number" id="childAge" class="form-control" required min="1" max="18">
                                </div>
                            </div>
                            <div class="form-group">
                                <label>Cédula del Niño (Si posee)</label>
                                <input type="text" id="childCedula" class="form-control" placeholder="Opcional">
                            </div>
                            <button type="submit" class="btn-submit">Confirmar Inscripción</button>
                        </form>
                    </div>

                    <div id="adminListWrapper">
                        <h3 id="listTitle">Listado General de Inscritos</h3>
                        <div id="adminNotice" style="color: var(--text-muted); font-size: 14px; display: none; margin-bottom: 10px;">
                            Los trabajadores solo pueden registrar e inscribir; las acciones de borrado son exclusivas del Administrador.
                        </div>
                        <div class="table-container">
                            <table>
                                <thead>
                                    <tr>
                                        <th>Área</th>
                                        <th>Representante / Cédula / Telf.</th>
                                        <th>Estudiante / Edad / Cédula</th>
                                        <th>Fecha</th>
                                        <th id="thAcciones">Acciones</th>
                                    </tr>
                                </thead>
                                <tbody id="tableInscritosCompleto"></tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <div class="panel">
                    <h3>Inscritos el Día de Hoy</h3>
                    <div style="font-size: 14px; margin-bottom: 10px; color: var(--text-muted);">
                        Fecha actual: <span id="currentDateSpan" style="color: white; font-weight: bold;"></span>
                    </div>
                    <div style="font-size: 24px; font-weight: bold; margin-bottom: 15px; color: var(--primary-hover);">
                        Total hoy: <span id="todayCount">0</span>
                    </div>
                    <div class="table-container">
                        <table>
                            <thead>
                                <tr>
                                    <th>Área</th>
                                    <th>Estudiante</th>
                                </tr>
                            </thead>
                            <tbody id="tableInscritosHoy"></tbody>
                        </table>
                    </div>
                </div>

            </div>
        </div>
    </div>

    <script>
        // =========================================================================
        // CONFIGURACIÓN DE FIREBASE (INTERNET)
        // Reemplaza estos datos con las credenciales de tu proyecto de Firebase
        // =========================================================================
        const firebaseConfig = {
            apiKey: "TU_API_KEY",
            authDomain: "TU_PROYECTO.firebaseapp.com",
            databaseURL: "https://TU_PROYECTO-default-rtdb.firebaseio.com/",
            projectId: "TU_PROYECTO",
            storageBucket: "TU_PROYECTO.appspot.com",
            messagingSenderId: "TU_SENDER_ID",
            appId: "TU_APP_ID"
        };
        
        // Inicializar Firebase
        firebase.initializeApp(firebaseConfig);
        const database = firebase.database();

        let currentRole = 'admin'; 
        let loggedUser = null;     
        let db = []; // Aquí se guardarán los registros que vengan de Internet

        window.onload = function() {
            document.getElementById('currentDateSpan').innerText = getTodayDateString();
            listenToDatabaseChanges(); // Empezar a escuchar la base de datos de internet
        };

        // Escucha cambios en tiempo real desde la nube
        function listenToDatabaseChanges() {
            database.ref('inscripciones').on('value', (snapshot) => {
                const data = snapshot.val();
                db = [];
                if (data) {
                    // Convertir el objeto de Firebase en una estructura de lista limpia
                    Object.keys(data).forEach(key => {
                        db.push({
                            id: key, // Usamos la clave única que genera Firebase
                            ...data[key]
                        });
                    });
                }
                // Si el usuario ya está adentro, actualiza las tablas al instante
                if (loggedUser) {
                    renderTables();
                }
            });
        }

        function setRole(role) {
            currentRole = role;
            document.getElementById('btnRoleAdmin').classList.toggle('active', role === 'admin');
            document.getElementById('btnRoleTrabajador').classList.toggle('active', role === 'trabajador');
            document.getElementById('loginError').style.display = 'none';
        }

        function handleLogin(event) {
            event.preventDefault();
            const userIn = document.getElementById('username').value.trim();
            const passIn = document.getElementById('password').value.trim();
            const errorDiv = document.getElementById('loginError');

            if (currentRole === 'admin' && userIn === 'admin' && passIn === 'admin') {
                loginSuccess('admin');
            } else if (currentRole === 'trabajador' && userIn === 'trabajador' && passIn === 'trabajador') {
                loginSuccess('trabajador');
            } else {
                errorDiv.style.display = 'block';
            }
        }

        function loginSuccess(role) {
            loggedUser = role;
            document.getElementById('loginSection').style.display = 'none';
            document.getElementById('dashboardSection').style.display = 'flex';
            document.getElementById('displayUser').innerText = role;

            if (role === 'admin') {
                document.getElementById('adminNotice').style.display = 'none';
                document.getElementById('thAcciones').style.display = 'table-cell';
                document.getElementById('listTitle').innerText = "Listado General de Inscritos (Vista Admin)";
            } else {
                document.getElementById('adminNotice').style.display = 'block';
                document.getElementById('thAcciones').style.display = 'none'; 
                document.getElementById('listTitle').innerText = "Listado General de Inscritos (Vista Trabajador)";
            }

            renderTables();
        }

        function handleLogout() {
            loggedUser = null;
            document.getElementById('username').value = '';
            document.getElementById('password').value = '';
            document.getElementById('inscriptionFormWrapper').style.display = 'none';
            document.getElementById('dashboardSection').style.display = 'none';
            document.getElementById('loginSection').style.display = 'block';
        }

        function openInscription(areaName) {
            document.getElementById('inscriptionFormWrapper').style.display = 'block';
            document.getElementById('formTitle').innerText = 'Inscripción para: ' + areaName;
            document.getElementById('selectedArea').value = areaName;
            document.getElementById('inscriptionForm').reset();
            document.getElementById('formTitle').scrollIntoView({ behavior: 'smooth' });
        }

        function saveInscription(event) {
            event.preventDefault();

            const newRecord = {
                area: document.getElementById('selectedArea').value,
                repName: document.getElementById('repName').value.trim(),
                repCedula: document.getElementById('repCedula').value.trim(),
                repPhone: document.getElementById('repPhone').value.trim(),
                childName: document.getElementById('childName').value.trim(),
                childAge: document.getElementById('childAge').value.trim(),
                childCedula: document.getElementById('childCedula').value.trim() || 'N/A',
                fecha: getTodayDateString()
            };

            // INTERNET: Guardar directamente en el nodo de Firebase
            database.ref('inscripciones').push(newRecord)
                .then(() => {
                    alert('¡Inscripción registrada con éxito en la Base de Datos Cloud!');
                    document.getElementById('inscriptionFormWrapper').style.display = 'none';
                })
                .catch((error) => {
                    alert('Error de conexión al guardar: ' + error.message);
                });
        }

        function deleteRecord(id) {
            if (confirm('¿Está seguro de que desea eliminar esta inscripción permanentemente de la nube?')) {
                // INTERNET: Borrar registro específico usando su ID único
                database.ref('inscripciones/' + id).remove()
                    .then(() => {
                        alert('Registro eliminado.');
                    })
                    .catch((error) => {
                        alert('Error al eliminar: ' + error.message);
                    });
            }
        }

        function renderTables() {
            const tbodyCompleto = document.getElementById('tableInscritosCompleto');
            const tbodyHoy = document.getElementById('tableInscritosHoy');
            const todayCountSpan = document.getElementById('todayCount');
            const hoyStr = getTodayDateString();

            tbodyCompleto.innerHTML = '';
            tbodyHoy.innerHTML = '';
            let contadorHoy = 0;

            db.forEach(item => {
                const tr = document.createElement('tr');
                
                // Pasamos el ID único (string) de Firebase entre comillas en la función onclick
                let accionesHtml = `<td><button class="btn-delete" onclick="deleteRecord('${item.id}')">Borrar</button></td>`;
                if (loggedUser !== 'admin') {
                    accionesHtml = ''; 
                }

                tr.innerHTML = `
                    <td><span class="badge-area">${item.area}</span></td>
                    <td><strong>${item.repName}</strong><br><small>C.I: ${item.repCedula} | Tlf: ${item.repPhone}</small></td>
                    <td><strong>${item.childName}</strong><br><small>Edad: ${item.childAge} años | C.I: ${item.childCedula}</small></td>
                    <td>${item.fecha}</td>
                    ${accionesHtml}
                `;
                tbodyCompleto.appendChild(tr);

                if (item.fecha === hoyStr) {
                    contadorHoy++;
                    const trHoy = document.createElement('tr');
                    trHoy.innerHTML = `
                        <td><small>${item.area}</small></td>
                        <td><strong>${item.childName}</strong></td>
                    `;
                    tbodyHoy.appendChild(trHoy);
                }
            });

            todayCountSpan.innerText = contadorHoy;

            if (db.length === 0) {
                tbodyCompleto.innerHTML = `<tr><td colspan="${loggedUser === 'admin' ? 5 : 4}" style="text-align:center; color:var(--text-muted);">No hay estudiantes inscritos actualmente en la nube.</td></tr>`;
            }
            if (contadorHoy === 0) {
                tbodyHoy.innerHTML = `<tr><td colspan="2" style="text-align:center; color:var(--text-muted); font-size:12px;">Ninguno el día de hoy.</td></tr>`;
            }
        }

        function getTodayDateString() {
            const d = new Date();
            const day = String(d.getDate()).padStart(2, '0');
            const month = String(d.getMonth() + 1).padStart(2, '0');
            const year = d.getFullYear();
            return `${day}/${month}/${year}`;
        }
    </script>
</body>
</html>
