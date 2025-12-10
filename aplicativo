<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gestor de Visitas - Agente de Saude Ítalo</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Leaflet CSS -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            color: #333;
            min-height: 100vh;
        }
        
        .container {
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }
        
        header {
            background-color: #2c3e50;
            color: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            text-align: center;
        }
        
        header h1 {
            margin-bottom: 10px;
            font-size: 2.2rem;
        }
        
        header p {
            opacity: 0.9;
            font-size: 1.1rem;
        }
        
        .content {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
        }
        
        .form-section, .visits-section {
            background-color: white;
            border-radius: 10px;
            padding: 25px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
        }
        
        .form-section {
            flex: 1;
            min-width: 300px;
        }
        
        .visits-section {
            flex: 1;
            min-width: 300px;
        }
        
        .map-section {
            flex: 2;
            min-width: 600px;
            height: 500px;
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
        }
        
        #map {
            width: 100%;
            height: 100%;
        }
        
        h2 {
            color: #2c3e50;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid #3498db;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        h2 i {
            color: #3498db;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 600;
            color: #2c3e50;
        }
        
        input, textarea {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 6px;
            font-size: 1rem;
            transition: border-color 0.3s;
        }
        
        input:focus, textarea:focus {
            border-color: #3498db;
            outline: none;
            box-shadow: 0 0 0 2px rgba(52, 152, 219, 0.2);
        }
        
        textarea {
            min-height: 100px;
            resize: vertical;
        }
        
        .btn {
            background-color: #3498db;
            color: white;
            border: none;
            padding: 12px 20px;
            border-radius: 6px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            width: 100%;
        }
        
        .btn:hover {
            background-color: #2980b9;
        }
        
        .btn-delete {
            background-color: #e74c3c;
            padding: 8px 12px;
            font-size: 0.9rem;
            width: auto;
        }
        
        .btn-delete:hover {
            background-color: #c0392b;
        }
        
        .visits-list {
            max-height: 400px;
            overflow-y: auto;
            padding-right: 10px;
        }
        
        .visit-item {
            background-color: #f8f9fa;
            border-radius: 8px;
            padding: 15px;
            margin-bottom: 15px;
            border-left: 4px solid #3498db;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
            transition: transform 0.2s;
        }
        
        .visit-item:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }
        
        .visit-item-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 10px;
        }
        
        .visit-address {
            font-weight: 600;
            color: #2c3e50;
            font-size: 1.1rem;
        }
        
        .visit-datetime {
            color: #7f8c8d;
            font-size: 0.9rem;
            display: flex;
            align-items: center;
            gap: 5px;
            margin-top: 5px;
        }
        
        .visit-notes {
            margin-top: 10px;
            padding-top: 10px;
            border-top: 1px dashed #ddd;
            color: #555;
            font-size: 0.95rem;
        }
        
        .empty-list {
            text-align: center;
            color: #7f8c8d;
            padding: 30px;
            font-style: italic;
        }
        
        .legend {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 10px;
            flex-wrap: wrap;
        }
        
        .legend-item {
            display: flex;
            align-items: center;
            gap: 5px;
            font-size: 0.9rem;
        }
        
        .legend-color {
            width: 15px;
            height: 15px;
            border-radius: 50%;
        }
        
        .scheduled {
            background-color: #3498db;
        }
        
        .visited {
            background-color: #2ecc71;
        }
        
        .footer {
            text-align: center;
            color: #7f8c8d;
            font-size: 0.9rem;
            padding: 15px;
            margin-top: 10px;
        }
        
        @media (max-width: 1200px) {
            .content {
                flex-direction: column;
            }
            
            .map-section {
                min-width: 100%;
                height: 400px;
            }
        }
        
        @media (max-width: 768px) {
            .container {
                padding: 10px;
            }
            
            .form-section, .visits-section, .map-section {
                padding: 15px;
            }
            
            header h1 {
                font-size: 1.8rem;
            }
            
            .map-section {
                height: 350px;
            }
            
            .visit-item-header {
                flex-direction: column;
                gap: 10px;
            }
            
            .btn-delete {
                align-self: flex-end;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1><i class="fas fa-building"></i> Gestor de Visitas - Agente de Saude Ítalo</h1>
            <p>Registre e gerencie suas visitas de fiscalização com localização no mapa</p>
        </header>
        
        <div class="content">
            <div class="form-section">
                <h2><i class="fas fa-calendar-plus"></i> Agendar Nova Visita</h2>
                <form id="visitForm">
                    <div class="form-group">
                        <label for="address"><i class="fas fa-map-marker-alt"></i> Endereço do Imóvel *</label>
                        <input type="text" id="address" placeholder="Ex: Rua das Flores, 123 - Centro, São Paulo/SP" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="scheduledDate"><i class="fas fa-calendar-day"></i> Data e Hora Agendadas *</label>
                        <input type="datetime-local" id="scheduledDate" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="visitedDate"><i class="fas fa-clock"></i> Data e Hora da Visita Realizada</label>
                        <input type="datetime-local" id="visitedDate">
                    </div>
                    
                    <div class="form-group">
                        <label for="notes"><i class="fas fa-sticky-note"></i> Observações</label>
                        <textarea id="notes" placeholder="Detalhes sobre a fiscalização, problemas encontrados, etc."></textarea>
                    </div>
                    
                    <button type="submit" class="btn">
                        <i class="fas fa-save"></i> Salvar Visita
                    </button>
                </form>
            </div>
            
            <div class="visits-section">
                <h2><i class="fas fa-list"></i> Visitas Agendadas</h2>
                <div class="visits-list" id="visitsList">
                    <div class="empty-list" id="emptyListMessage">
                        Nenhuma visita agendada ainda. Adicione sua primeira visita usando o formulário.
                    </div>
                </div>
                <div class="legend">
                    <div class="legend-item">
                        <div class="legend-color scheduled"></div>
                        <span>Visita Agendada</span>
                    </div>
                    <div class="legend-item">
                        <div class="legend-color visited"></div>
                        <span>Visita Realizada</span>
                    </div>
                </div>
            </div>
            
            <div class="map-section">
                <h2><i class="fas fa-map"></i> Mapa de Localização</h2>
                <div id="map"></div>
            </div>
        </div>
        
        <div class="footer">
            <p><i class="fas fa-info-circle"></i> Os dados são armazenados localmente no seu navegador</p>
        </div>
    </div>

    <!-- Leaflet JS -->
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    
    <script>
        // Inicializar mapa
        const map = L.map('map').setView([-23.5505, -46.6333], 12); // São Paulo como padrão
        
        // Adicionar camada do mapa
        L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
            attribution: '&copy; <a href="https://www.openstreetmap.org/copyright">OpenStreetMap</a> contributors'
        }).addTo(map);
        
        // Array de visitas
        let visits = JSON.parse(localStorage.getItem('propertyVisits')) || [];
        
        // Marcadores do mapa
        let markers = [];
        
        // Inicializar a aplicação
        document.addEventListener('DOMContentLoaded', function() {
            // Configurar data/hora atual como padrão
            const now = new Date();
            const localDateTime = new Date(now.getTime() - now.getTimezoneOffset() * 60000).toISOString().slice(0, 16);
            document.getElementById('scheduledDate').value = localDateTime;
            document.getElementById('visitedDate').value = localDateTime;
            
            // Carregar visitas salvas
            loadVisits();
            
            // Adicionar evento ao formulário
            document.getElementById('visitForm').addEventListener('submit', addVisit);
        });
        
        // Função para adicionar uma nova visita
        function addVisit(e) {
            e.preventDefault();
            
            const address = document.getElementById('address').value.trim();
            const scheduledDate = document.getElementById('scheduledDate').value;
            const visitedDate = document.getElementById('visitedDate').value;
            const notes = document.getElementById('notes').value.trim();
            
            // Validar endereço
            if (!address) {
                alert('Por favor, insira um endereço válido.');
                return;
            }
            
            // Criar objeto de visita
            const visit = {
                id: Date.now(), // ID único baseado no timestamp
                address: address,
                scheduledDate: scheduledDate,
                visitedDate: visitedDate,
                notes: notes,
                coordinates: null // Será preenchido após geocodificação
            };
            
            // Adicionar à lista
            visits.push(visit);
            
            // Salvar no localStorage
            saveVisits();
            
            // Geocodificar endereço para obter coordenadas
            geocodeAddress(visit);
            
            // Limpar formulário
            document.getElementById('visitForm').reset();
            
            // Restaurar data/hora atual como padrão
            const now = new Date();
            const localDateTime = new Date(now.getTime() - now.getTimezoneOffset() * 60000).toISOString().slice(0, 16);
            document.getElementById('scheduledDate').value = localDateTime;
            document.getElementById('visitedDate').value = localDateTime;
            
            // Atualizar lista e mapa
            loadVisits();
            
            // Feedback visual
            alert('Visita agendada com sucesso!');
        }
        
        // Função para geocodificar endereço
        function geocodeAddress(visit) {
            // Usar Nominatim (OpenStreetMap) para geocodificação
            const url = `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(visit.address)}`;
            
            fetch(url)
                .then(response => response.json())
                .then(data => {
                    if (data && data.length > 0) {
                        // Atualizar visita com coordenadas
                        visit.coordinates = {
                            lat: parseFloat(data[0].lat),
                            lng: parseFloat(data[0].lon)
                        };
                        
                        // Salvar visitas atualizadas
                        saveVisits();
                        
                        // Atualizar mapa
                        updateMap();
                    } else {
                        console.log('Endereço não encontrado no mapa:', visit.address);
                    }
                })
                .catch(error => {
                    console.error('Erro na geocodificação:', error);
                });
        }
        
        // Função para carregar e exibir visitas
        function loadVisits() {
            const visitsList = document.getElementById('visitsList');
            const emptyListMessage = document.getElementById('emptyListMessage');
            
            // Limpar lista
            visitsList.innerHTML = '';
            
            if (visits.length === 0) {
                emptyListMessage.style.display = 'block';
                visitsList.appendChild(emptyListMessage);
                return;
            }
            
            emptyListMessage.style.display = 'none';
            
            // Ordenar visitas por data agendada (mais próximas primeiro)
            visits.sort((a, b) => new Date(a.scheduledDate) - new Date(b.scheduledDate));
            
            // Adicionar cada visita à lista
            visits.forEach(visit => {
                const visitElement = document.createElement('div');
                visitElement.className = 'visit-item';
                visitElement.id = `visit-${visit.id}`;
                
                // Formatar datas
                const scheduledDate = new Date(visit.scheduledDate);
                const scheduledDateStr = scheduledDate.toLocaleDateString('pt-BR') + ' ' + 
                    scheduledDate.toLocaleTimeString('pt-BR', {hour: '2-digit', minute:'2-digit'});
                
                let visitedDateStr = 'Não realizada';
                let isVisited = false;
                
                if (visit.visitedDate && visit.visitedDate.trim() !== '') {
                    const visitedDate = new Date(visit.visitedDate);
                    visitedDateStr = visitedDate.toLocaleDateString('pt-BR') + ' ' + 
                        visitedDate.toLocaleTimeString('pt-BR', {hour: '2-digit', minute:'2-digit'});
                    
                    // Determinar se a visita foi realizada (data no passado)
                    isVisited = visitedDate <= new Date();
                }
                
                visitElement.innerHTML = `
                    <div class="visit-item-header">
                        <div>
                            <div class="visit-address">${visit.address}</div>
                            <div class="visit-datetime">
                                <i class="far fa-calendar-alt"></i>
                                <strong>Agendada:</strong> ${scheduledDateStr}
                            </div>
                            <div class="visit-datetime">
                                <i class="far fa-clock"></i>
                                <strong>Realizada:</strong> ${visitedDateStr}
                            </div>
                        </div>
                        <button class="btn btn-delete" onclick="deleteVisit(${visit.id})">
                            <i class="fas fa-trash"></i> Excluir
                        </button>
                    </div>
                    ${visit.notes ? `<div class="visit-notes"><strong>Observações:</strong> ${visit.notes}</div>` : ''}
                `;
                
                // Adicionar borda colorida baseada no status
                if (isVisited) {
                    visitElement.style.borderLeftColor = '#2ecc71';
                } else {
                    visitElement.style.borderLeftColor = '#3498db';
                }
                
                visitsList.appendChild(visitElement);
            });
            
            // Atualizar mapa
            updateMap();
        }
        
        // Função para deletar uma visita
        function deleteVisit(id) {
            if (confirm('Tem certeza que deseja excluir esta visita?')) {
                // Encontrar índice da visita
                const index = visits.findIndex(visit => visit.id === id);
                
                if (index !== -1) {
                    // Remover do array
                    visits.splice(index, 1);
                    
                    // Salvar no localStorage
                    saveVisits();
                    
                    // Atualizar interface
                    loadVisits();
                    
                    // Feedback visual
                    alert('Visita excluída com sucesso!');
                }
            }
        }
        
        // Função para atualizar o mapa com marcadores
        function updateMap() {
            // Limpar marcadores existentes
            markers.forEach(marker => map.removeLayer(marker));
            markers = [];
            
            // Adicionar novos marcadores
            visits.forEach(visit => {
                if (visit.coordinates) {
                    // Determinar se a visita foi realizada
                    let isVisited = false;
                    if (visit.visitedDate && visit.visitedDate.trim() !== '') {
                        const visitedDate = new Date(visit.visitedDate);
                        isVisited = visitedDate <= new Date();
                    }
                    
                    // Criar ícone baseado no status
                    const iconColor = isVisited ? '#2ecc71' : '#3498db';
                    
                    const customIcon = L.divIcon({
                        className: 'custom-marker',
                        html: `<div style="background-color: ${iconColor}; width: 20px; height: 20px; border-radius: 50%; border: 3px solid white; box-shadow: 0 0 5px rgba(0,0,0,0.5);"></div>`,
                        iconSize: [26, 26],
                        iconAnchor: [13, 13]
                    });
                    
                    const marker = L.marker([visit.coordinates.lat, visit.coordinates.lng], {icon: customIcon})
                        .bindPopup(`
                            <div style="min-width: 200px;">
                                <strong>${visit.address}</strong><br>
                                <hr style="margin: 5px 0;">
                                <strong>Agendada:</strong> ${new Date(visit.scheduledDate).toLocaleString('pt-BR')}<br>
                                ${visit.visitedDate ? `<strong>Realizada:</strong> ${new Date(visit.visitedDate).toLocaleString('pt-BR')}<br>` : ''}
                                ${visit.notes ? `<strong>Observações:</strong> ${visit.notes}` : ''}
                            </div>
                        `);
                    
                    marker.addTo(map);
                    markers.push(marker);
                }
            });
            
            // Ajustar visão do mapa se houver marcadores
            if (markers.length > 0) {
                const group = new L.featureGroup(markers);
                map.fitBounds(group.getBounds().pad(0.1));
            }
        }
        
        // Função para salvar visitas no localStorage
        function saveVisits() {
            localStorage.setItem('propertyVisits', JSON.stringify(visits));
        }
        
        // Permitir buscar endereço no mapa
        document.getElementById('address').addEventListener('change', function() {
            // Atualizar mapa quando um novo endereço é inserido (apenas visualização)
            const address = this.value;
            if (address.trim() !== '') {
                const url = `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(address)}`;
                
                fetch(url)
                    .then(response => response.json())
                    .then(data => {
                        if (data && data.length > 0) {
                            const lat = parseFloat(data[0].lat);
                            const lng = parseFloat(data[0].lon);
                            map.setView([lat, lng], 15);
                            
                            // Adicionar marcador temporário
                            const tempMarker = L.marker([lat, lng])
                                .bindPopup(`<strong>Endereço digitado:</strong><br>${address}`)
                                .addTo(map);
                            
                            // Remover após alguns segundos
                            setTimeout(() => {
                                if (map.hasLayer(tempMarker)) {
                                    map.removeLayer(tempMarker);
                                }
                            }, 5000);
                        }
                    })
                    .catch(error => {
                        console.error('Erro na busca do endereço:', error);
                    });
            }
        });
        
        // Adicionar botão para limpar todas as visitas (opcional)
        function addClearAllButton() {
            const clearButton = document.createElement('button');
            clearButton.className = 'btn btn-delete';
            clearButton.style.marginTop = '10px';
            clearButton.innerHTML = '<i class="fas fa-trash-alt"></i> Limpar Todas as Visitas';
            clearButton.onclick = function() {
                if (confirm('Tem certeza que deseja excluir TODAS as visitas? Esta ação não pode ser desfeita.')) {
                    visits = [];
                    saveVisits();
                    loadVisits();
                    alert('Todas as visitas foram excluídas.');
                }
            };
            
            const visitsSection = document.querySelector('.visits-section');
            visitsSection.appendChild(clearButton);
        }
        
        // Inicializar botão de limpar todas as visitas
        setTimeout(addClearAllButton, 1000);
    </script>
</body>
</html>
