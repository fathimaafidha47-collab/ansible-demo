document.addEventListener("DOMContentLoaded", () => {
  // 1. Mobile Navigation Toggle
  const menuToggle = document.getElementById("menu-toggle");
  const navMenu = document.getElementById("nav-menu");

  menuToggle.addEventListener("click", () => {
    navMenu.classList.toggle("active");
  });

  // Close mobile menu when a link is clicked
  document.querySelectorAll(".nav-links a").forEach(link => {
    link.addEventListener("click", () => {
      navMenu.classList.remove("active");
    });
  });

  // 2. Contact Form Handling
  const contactForm = document.getElementById("contact-form");
  const feedback = document.getElementById("form-feedback");

  contactForm.addEventListener("submit", (e) => {
    e.preventDefault();
    const name = document.getElementById("name").value.trim();

    feedback.textContent = `Thank you, ${name}! Your message has been sent.`;
    contactForm.reset();

    // Clear message after 5 seconds
    setTimeout(() => {
      feedback.textContent = "";
    }, 5000);
  });

  // 3. Dynamic Copyright Year
  document.getElementById("year").textContent = new Date().getFullYear();
});
