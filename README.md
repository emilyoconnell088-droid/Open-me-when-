# Open-me-when-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Open Me When...</title>
  <style>
    body {
      font-family: 'Poppins', sans-serif;
      background: #fceeff;
      margin: 0;
      padding: 20px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    h1 {
      color: #ff4da6;
      margin-bottom: 20px;
    }
    .controls {
      margin-bottom: 20px;
      text-align: center;
      width: 100%;
    }
    .controls button {
      background: #ff4da6;
      border: none;
      padding: 10px 20px;
      border-radius: 10px;
      color: white;
      font-size: 16px;
      cursor: pointer;
      margin-bottom: 20px;
    }
    .controls button:hover {
      background: #e60073;
    }
    .card-container {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
      gap: 20px;
      width: 100%;
      max-width: 900px;
    }
    .card {
      background: white;
      border-radius: 15px;
      padding: 20px;
      box-shadow: 0 5px 10px rgba(0,0,0,0.1);
      cursor: pointer;
      text-align: center;
      transition: transform 0.2s ease;
      border: 2px dashed #ff99cc;
      word-wrap: break-word;
    }
    .card:hover {
      transform: scale(1.05);
      background: #fff0f6;
    }
    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(0,0,0,0.6);
      justify-content: center;
      align-items: center;
      overflow-y: auto;
      padding: 20px;
    }
    .modal-content {
      background: #fff;
      padding: 30px;
      border-radius: 20px;
      max-width: 700px;
      width: 95%;
      text-align: center;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      animation: popIn 0.3s ease;
    }
    @keyframes popIn {
      from { transform: scale(0.8); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }
    .close-btn, .edit-btn, .save-btn {
      background: #ff4da6;
      border: none;
      padding: 10px 20px;
      border-radius: 10px;
      color: white;
      margin-top: 20px;
      cursor: pointer;
      font-size: 16px;
    }
    .close-btn:hover, .edit-btn:hover, .save-btn:hover {
      background: #e60073;
    }
    .edit-area {
      display: none;
      margin-top: 15px;
    }
    textarea, input {
      width: 100%;
      margin-bottom: 10px;
      padding: 12px;
      border-radius: 8px;
      border: 1px solid #ccc;
      font-size: 16px;
    }
    textarea {
      min-height: 200px;
      resize: vertical;
    }
    #modal-message {
      white-space: pre-wrap;
      text-align: left;
      max-height: 400px;
      overflow-y: auto;
      padding: 10px;
    }
  </style>
</head>
<body>
  <h1>💌 Open Me When...</h1>
  <div class="controls">
    <button onclick="createCard()">+ Add New Card</button>
  </div>
  <div class="card-container" id="card-container"></div>

  <div id="modal" class="modal">
    <div class="modal-content">
      <h2 id="modal-title"></h2>
      <p id="modal-message"></p>
      <img id="modal-image" src="" alt="" style="max-width:100%; border-radius:10px; display:none; margin-top:15px;">
      
      <div class="edit-area" id="edit-area">
        <input type="text" id="edit-title" placeholder="Edit title">
        <textarea id="edit-message" rows="10" placeholder="Edit message (you can type a lot)"></textarea>
        <input type="text" id="edit-image" placeholder="Image URL (optional)">
        <button class="save-btn" onclick="saveEdits()">Save</button>
      </div>

      <button class="edit-btn" onclick="toggleEdit()">Edit</button>
      <button class="close-btn" onclick="closeCard()">Close</button>
    </div>
  </div>

  <script>
    let cards = JSON.parse(localStorage.getItem('cards')) || {
      'when-sad': {title: 'When You’re Sad 💔', message: 'Remember, you are my sunshine even on cloudy days. I love you endlessly.', image: ''},
      'when-happy': {title: 'When You’re Happy 🌸', message: 'I love seeing your smile. It makes my whole world brighter!', image: ''},
      'when-miss-me': {title: 'When You Miss Me 💕', message: 'I’m always with you, no matter the distance. Close your eyes and feel my hug.', image: ''},
      'when-cant-sleep': {title: 'When You Can’t Sleep 🌙', message: 'Imagine me cuddling you until you drift off. Sweet dreams, my love.', image: ''}
    };

    const cardContainer = document.getElementById('card-container');

    function renderCards() {
      cardContainer.innerHTML = '';
      for (let key in cards) {
        const card = document.createElement('div');
        card.className = 'card';
        card.innerText = cards[key].title;
        card.onclick = () => openCard(key);
        cardContainer.appendChild(card);
      }
    }
    renderCards();

    let currentKey = '';
    function openCard(key) {
      currentKey = key;
      document.getElementById('modal-title').innerText = cards[key].title;
      document.getElementById('modal-message').innerText = cards[key].message;
      if(cards[key].image){
        document.getElementById('modal-image').src = cards[key].image;
        document.getElementById('modal-image').style.display = 'block';
      } else {
        document.getElementById('modal-image').style.display = 'none';
      }
      document.getElementById('modal').style.display = 'flex';
      document.getElementById('edit-area').style.display = 'none';
    }

    function closeCard() {
      document.getElementById('modal').style.display = 'none';
    }

    function toggleEdit() {
      document.getElementById('edit-area').style.display = 'block';
      document.getElementById('edit-title').value = cards[currentKey].title;
      document.getElementById('edit-message').value = cards[currentKey].message;
      document.getElementById('edit-image').value = cards[currentKey].image;
    }

    function saveEdits() {
      cards[currentKey].title = document.getElementById('edit-title').value;
      cards[currentKey].message = document.getElementById('edit-message').value;
      cards[currentKey].image = document.getElementById('edit-image').value;
      localStorage.setItem('cards', JSON.stringify(cards));
      renderCards();
      openCard(currentKey);
    }

    function createCard() {
      const id = 'card-' + Date.now();
      cards[id] = {title: 'New Card', message: 'Write your message here...', image: ''};
      localStorage.setItem('cards', JSON.stringify(cards));
      renderCards();
      openCard(id);
    }
  </script>
</body>
</html>
