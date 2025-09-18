#Create a model form:
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Create Goal Modal — Demo</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f7f9fb;
      margin: 0;
      padding: 0;
    }

    .page {
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .open-btn {
      background: #111;
      color: #fff;
      border: none;
      padding: 10px 16px;
      border-radius: 6px;
      cursor: pointer;
      font-weight: 600;
    }

    .backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.55);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 100;
    }
    .backdrop.show { display: flex; }

    .modal {
      width: 500px;
      max-width: 95%;
      background: #fff;
      border-radius: 10px;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      padding: 20px 24px;
      position: relative;
    }

    .modal h2 {
      margin: 0 0 15px 0;
    }

    .modal label {
      font-size: 14px;
      display: block;
      margin-top: 12px;
      margin-bottom: 4px;
    }

    .modal input,
    .modal textarea,
    .modal select {
      width: 100%;
      padding: 8px 10px;
      border: 1px solid #ccc;
      border-radius: 6px;
      font-size: 14px;
    }

    .milestone-row {
      display: flex;
      gap: 6px;
      margin-top: 8px;
    }

    .milestone-row input {
      flex: 1;
    }

    .trash {
      border: none;
      background: #eee;
      padding: 0 10px;
      border-radius: 6px;
      cursor: pointer;
    }

    .add-milestone {
      margin-top: 8px;
      background: #f9f9f9;
      border: 1px dashed #bbb;
      padding: 6px 10px;
      border-radius: 6px;
      cursor: pointer;
    }

    .modal-footer {
      display: flex;
      justify-content: flex-end;
      gap: 10px;
      margin-top: 18px;
    }

    .btn {
      padding: 8px 14px;
      border-radius: 6px;
      border: 1px solid #ccc;
      cursor: pointer;
      font-weight: 600;
    }

    .btn.primary {
      background: #111;
      color: #fff;
      border: none;
    }

    .btn.ghost {
      background: #fff;
    }

    .close {
      position: absolute;
      right: 12px;
      top: 10px;
      border: none;
      background: transparent;
      font-size: 18px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="page">
    <button class="open-btn" id="openModalBtn">+ New Goal</button>
  </div>

  <div class="backdrop" id="backdrop">
    <div class="modal">
      <button class="close" id="closeModalBtn">&times;</button>
      <h2>Create New Goal</h2>

      <form id="goalForm">
        <label for="title">Title</label>
        <input type="text" id="title" name="title" placeholder="Enter a title" required />

        <label for="desc">Description</label>
        <textarea id="desc" name="description" placeholder="Write a short description"></textarea>

        <label for="category">Category</label>
        <select id="category" name="category">
          <option>Academic</option>
          <option>Personal</option>
          <option>Fitness</option>
          <option>Career</option>
          <option>Other</option>
        </select>

        <label for="targetDate">Target Date</label>
        <input type="date" id="targetDate" name="targetDate" />

        <label>Milestones</label>
        <div id="milestonesContainer">
          <div class="milestone-row">
            <input type="text" name="milestone[]" placeholder="Milestone 1" />
            <button type="button" class="trash">🗑</button>
          </div>
        </div>
        <button type="button" class="add-milestone" id="addMilestoneBtn">+ Add Milestone</button>

        <div class="modal-footer">
          <button type="button" class="btn ghost" id="cancelBtn">Cancel</button>
          <button type="submit" class="btn primary">Create Goal</button>
        </div>
      </form>
    </div>
  </div>

  <script>
    const backdrop = document.getElementById('backdrop');
    const openModalBtn = document.getElementById('openModalBtn');
    const closeModalBtn = document.getElementById('closeModalBtn');
    const cancelBtn = document.getElementById('cancelBtn');
    const addMilestoneBtn = document.getElementById('addMilestoneBtn');
    const milestonesContainer = document.getElementById('milestonesContainer');
    const goalForm = document.getElementById('goalForm');

    // Open / Close modal
    function openModal(){ backdrop.classList.add('show'); }
    function closeModal(){ backdrop.classList.remove('show'); }

    openModalBtn.addEventListener('click', openModal);
    closeModalBtn.addEventListener('click', closeModal);
    cancelBtn.addEventListener('click', closeModal);
    backdrop.addEventListener('click', (e)=>{ if(e.target === backdrop) closeModal(); });

    // Add milestone
    addMilestoneBtn.addEventListener('click', () => {
      const index = milestonesContainer.querySelectorAll('.milestone-row').length + 1;
      const row = document.createElement('div');
      row.className = 'milestone-row';
      row.innerHTML = `
        <input type="text" name="milestone[]" placeholder="Milestone ${index}" />
        <button type="button" class="trash">🗑</button>
      `;
      milestonesContainer.appendChild(row);
    });

    // Remove milestone
    milestonesContainer.addEventListener('click', (e)=>{
      if(e.target.classList.contains('trash')){
        const row = e.target.closest('.milestone-row');
        if(row) row.remove();
      }
    });

    // Handle form submit
    goalForm.addEventListener('submit', (e)=>{
      e.preventDefault();
      const data = new FormData(goalForm);
      const payload = {
        title: data.get('title'),
        description: data.get('description'),
        category: data.get('category'),
        targetDate: data.get('targetDate'),
        milestones: data.getAll('milestone[]').filter(Boolean)
      };
      console.log('Goal payload:', payload);
      alert('Goal created! Check console for payload.');
      closeModal();
    });
  </script>
</body>
</html>

