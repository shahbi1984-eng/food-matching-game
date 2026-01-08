<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Food Matching Game</title>
<style>
  body {
    font-family: Arial, sans-serif;
    padding: 10px;
    background: #f2f2f2;
  }

  h2, #score {
    text-align: center;
  }

  .container {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
    margin-top: 10px;
  }

  .items, .categories {
    background: #fff;
    border-radius: 10px;
    padding: 15px;
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  }

  .items {
    flex: 1 1 200px;
    max-width: 300px;
  }

  .item {
    background: #e0e0e0;
    margin: 8px 0;
    padding: 10px;
    border-radius: 5px;
    cursor: grab;
    text-align: center;
    transition: transform 0.3s, opacity 0.3s;
  }

  .categories {
    flex: 2 1 300px;
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
  }

  .category {
    background: #f9f9f9;
    padding: 15px;
    border-radius: 10px;
    min-height: 80px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    transition: border 0.3s;
  }

  .category h3 {
    margin-bottom: 10px;
  }

  .category.correct {
    border: 2px solid green;
  }

  .category.incorrect {
    border: 2px solid red;
  }

  #resetButton {
    display: block;
    margin: 10px auto;
    padding: 10px 20px;
    font-size: 16px;
    border-radius: 8px;
    border: none;
    background: #4CAF50;
    color: white;
    cursor: pointer;
  }

  #resetButton:hover {
    background: #45a049;
  }

  /* Popup styles */
  #popup {
    display: none;
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: #fff;
    border-radius: 15px;
    padding: 25px;
    box-shadow: 0 8px 16px rgba(0,0,0,0.3);
    text-align: center;
    z-index: 1000;
    opacity: 0;
    transition: opacity 0.4s;
  }

  #popup.show {
    display: block;
    opacity: 1;
  }

  #popup h2 {
    margin-bottom: 15px;
    color: #4CAF50;
  }

  #popup button {
    padding: 10px 20px;
    border: none;
    border-radius: 8px;
    background: #4CAF50;
    color: white;
    font-size: 16px;
    cursor: pointer;
  }

  #popup button:hover {
    background: #45a049;
  }

  @media (max-width: 600px) {
    .container {
      flex-direction: column;
      align-items: center;
    }

    .categories {
      grid-template-columns: 1fr;
    }
  }
</style>
</head>
<body>

<h2>Drag and Drop the Food Items to Their Category</h2>
<div id="score">Score: 0</div>
<button id="resetButton">Reset Game</button>

<div class="container">
  <div class="items" id="itemsContainer"></div>

  <div class="categories">
    <div class="category" data-category="dairy"><h3>Dairy</h3></div>
    <div class="category" data-category="meat"><h3>Meat</h3></div>
    <div class="category" data-category="vegetables"><h3>Vegetables</h3></div>
    <div class="category" data-category="drink"><h3>Drink</h3></div>
    <div class="category" data-category="grains"><h3>Grains</h3></div>
    <div class="category" data-category="fruits"><h3>Fruits</h3></div>
  </div>
</div>

<!-- Popup -->
<div id="popup">
  <h2>Congratulations!</h2>
  <p>You matched all the food items correctly!</p>
  <button id="popupReset">Play Again</button>
</div>

<script>
const initialItems = [
  {name:"Apples", category:"fruits"},
  {name:"Oranges", category:"fruits"},
  {name:"Grapes", category:"fruits"},
  {name:"Strawberries", category:"fruits"},
  {name:"Carrots", category:"vegetables"},
  {name:"Onions", category:"vegetables"},
  {name:"Potatoes", category:"vegetables"},
  {name:"Tomatoes", category:"vegetables"},
  {name:"Pumpkin", category:"vegetables"},
  {name:"Cheese", category:"dairy"},
  {name:"Milk", category:"dairy"},
  {name:"Butter", category:"dairy"},
  {name:"Fish", category:"meat"},
  {name:"Rice", category:"grains"},
  {name:"Flour", category:"grains"},
  {name:"Lemons", category:"fruits"},
  {name:"Beans", category:"vegetables"},
  {name:"Chicken", category:"meat"},
  {name:"Couscous", category:"grains"}
];

let score = 0;
const totalItems = initialItems.length;
const scoreDisplay = document.getElementById('score');
const itemsContainer = document.getElementById('itemsContainer');
const categories = document.querySelectorAll('.category');
const resetButton = document.getElementById('resetButton');
const popup = document.getElementById('popup');
const popupReset = document.getElementById('popupReset');

function createItems() {
  itemsContainer.innerHTML = '';
  initialItems.forEach(item => {
    const div = document.createElement('div');
    div.className = 'item';
    div.draggable = true;
    div.textContent = item.name;
    div.dataset.category = item.category;
    div.addEventListener('dragstart', e => {
      e.dataTransfer.setData('text', div.textContent);
      e.dataTransfer.setData('category', div.dataset.category);
    });
    itemsContainer.appendChild(div);
  });
}

// Drag & Drop with slide animation
categories.forEach(cat => {
  cat.addEventListener('dragover', e => e.preventDefault());
  cat.addEventListener('drop', e => {
    e.preventDefault();
    const itemText = e.dataTransfer.getData('text');
    const itemCategory = e.dataTransfer.getData('category');

    if(itemCategory === cat.dataset.category){
      const newItem = document.createElement('div');
      newItem.textContent = itemText;
      newItem.className = 'item';
      newItem.style.cursor = 'default';
      newItem.style.transform = 'translateY(-20px)';
      newItem.style.opacity = 0;
      cat.appendChild(newItem);

      // Animate slide in
      setTimeout(() => {
        newItem.style.transform = 'translateY(0)';
        newItem.style.opacity = 1;
      }, 10);

      cat.classList.remove('incorrect');
      cat.classList.add('correct');

      // Remove from original container
      const originalItem = Array.from(document.querySelectorAll('#itemsContainer .item')).find(i => i.textContent === itemText);
      if(originalItem) originalItem.remove();

      score++;
      scoreDisplay.textContent = `Score: ${score}`;

      if(score === totalItems){
        setTimeout(() => popup.classList.add('show'), 300);
      }
    } else {
      cat.classList.remove('correct');
      cat.classList.add('incorrect');
      setTimeout(() => cat.classList.remove('incorrect'), 1000);
    }
  });
});

// Reset game function
function resetGame() {
  score = 0;
  scoreDisplay.textContent = `Score: ${score}`;
  categories.forEach(cat => {
    cat.classList.remove('correct', 'incorrect');
    const itemsInCat = Array.from(cat.querySelectorAll('.item'));
    itemsInCat.forEach(i => i.remove());
  });
  popup.classList.remove('show');
  createItems();
}

resetButton.addEventListener('click', resetGame);
popupReset.addEventListener('click', resetGame);

// Initial creation of items
createItems();
</script>

</body>
</html>
