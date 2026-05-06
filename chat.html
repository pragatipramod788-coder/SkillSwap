// Mock Database
const mockUsers = [
    { id: 1, name: "Alice Waters", teaches: "Python", wants: "Guitar", rating: 4.8, sessions: 12, match: 95, verified: true, image: 'https://i.pravatar.cc/150?u=1' },
    { id: 2, name: "Bob Martin", teaches: "Guitar", wants: "Python", rating: 4.5, sessions: 8, match: 90, verified: false, image: 'https://i.pravatar.cc/150?u=2' },
    { id: 3, name: "Charlie Kim", teaches: "UI/UX Design", wants: "React", rating: 4.9, sessions: 20, match: 70, verified: true, image: 'https://i.pravatar.cc/150?u=3' },
    { id: 4, name: "Diana Prince", teaches: "Marketing", wants: "Data Science", rating: 4.7, sessions: 15, match: 40, verified: true, image: 'https://i.pravatar.cc/150?u=4' }
];

// Current User State (Mock)
const currentUser = {
    name: "Alex",
    teaches: ["Python", "UI/UX Design"],
    wants: ["Guitar", "React"]
};

// Onboarding Logic
let currentStep = 1;
const totalSteps = 4;

function nextStep() {
    if (currentStep < totalSteps) {
        document.getElementById(`step-${currentStep}`).classList.remove('active');
        currentStep++;
        document.getElementById(`step-${currentStep}`).classList.add('active');
        updateProgress();
    } else {
        window.location.href = 'dashboard.html';
    }
}

function prevStep() {
    if (currentStep > 1) {
        document.getElementById(`step-${currentStep}`).classList.remove('active');
        currentStep--;
        document.getElementById(`step-${currentStep}`).classList.add('active');
        updateProgress();
    }
}

function updateProgress() {
    const progress = (currentStep / totalSteps) * 100;
    const pb = document.getElementById('onboarding-progress');
    if(pb) pb.style.width = `${progress}%`;
}

function loadDashboard() {
    const suggestionsGrid = document.getElementById('suggestions-grid');
    if (!suggestionsGrid) return;

    // Filter to show somewhat matching users
    const matches = mockUsers.sort((a,b) => b.match - a.match);
    
    setTimeout(() => {
        suggestionsGrid.innerHTML = ''; // Clear skeleton
        matches.forEach(user => {
            const card = `
            <div class="col-md-6 col-lg-6 mb-4">
                <div class="glass-card card h-100 border-0 p-3">
                    <div class="d-flex align-items-center mb-3">
                        <img src="${user.image}" class="rounded-circle me-3" width="60" height="60" alt="${user.name}">
                        <div>
                            <h5 class="mb-0 fw-bold">${user.name} ${user.verified ? '<i class="fas fa-check-circle text-primary fs-6"></i>' : ''}</h5>
                            <span class="badge bg-success bg-opacity-10 text-success rounded-pill mt-1"><i class="fas fa-magic me-1"></i> ${user.match}% Match</span>
                        </div>
                    </div>
                    <div class="mb-3">
                        <small class="text-muted d-block">Teaches:</small>
                        <span class="fw-semibold text-primary"><i class="fas fa-graduation-cap me-1"></i>${user.teaches}</span>
                    </div>
                    <div class="mb-4">
                        <small class="text-muted d-block">Wants to learn:</small>
                        <span class="fw-semibold text-secondary"><i class="fas fa-book-open me-1"></i>${user.wants}</span>
                    </div>
                    <div class="mt-auto d-flex gap-2">
                        <button class="btn btn-primary-gradient flex-grow-1 btn-sm" onclick="showToast('Connection request sent to ${user.name}')">Connect</button>
                        <a href="chat.html" class="btn btn-outline-primary btn-sm"><i class="fas fa-comment"></i></a>
                    </div>
                </div>
            </div>`;
            suggestionsGrid.innerHTML += card;
        });
    }, 1000); // 1s delay to show skeleton loading
}

// Toast logic
function showToast(message) {
    const toastContainer = document.getElementById('toast-container');
    if (!toastContainer) return;

    const toast = document.createElement('div');
    toast.className = 'toast align-items-center text-white bg-primary border-0 show mb-2';
    toast.setAttribute('role', 'alert');
    toast.setAttribute('aria-live', 'assertive');
    toast.setAttribute('aria-atomic', 'true');
    toast.innerHTML = `
        <div class="d-flex">
            <div class="toast-body fw-medium">
                ${message}
            </div>
            <button type="button" class="btn-close btn-close-white me-2 m-auto" data-bs-dismiss="toast" aria-label="Close" onclick="this.parentElement.parentElement.remove()"></button>
        </div>
    `;
    toastContainer.appendChild(toast);
    setTimeout(() => {
        toast.remove();
    }, 3000);
}

// Init Dashboard
document.addEventListener('DOMContentLoaded', () => {
    loadDashboard();
});
