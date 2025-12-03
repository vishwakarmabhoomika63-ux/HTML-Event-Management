# HTML-Event-Management
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StarEvents - Event Management</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f0f0f0;
        }

        header {
            background: #4C57FF;
            padding: 20px;
            color: white;
            text-align: center;
            font-size: 30px;
            font-weight: bold;
        }

        nav {
            background: #222;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            padding: 12px 20px;
            text-decoration: none;
            font-size: 18px;
        }

        nav a:hover {
            background: #4C57FF;
        }

        .section {
            padding: 40px;
            text-align: center;
        }

        /* Event Cards */
        .events {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
        }

        .event-card {
            background: white;
            width: 260px;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        /* Booking Form */
        form {
            background: white;
            width: 350px;
            margin: auto;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        form input, form button {
            width: 90%;
            padding: 12px;
            margin: 10px 0;
            border-radius: 5px;
            border: 1px solid #ccc;
        }

        button {
            background: #4C57FF;
            color: white;
            border: none;
            font-size: 18px;
            cursor: pointer;
        }

        button:hover {
            opacity: 0.8;
        }

        /* Testimonials */
        .testimonial {
            width: 300px;
            margin: 15px auto;
            background: white;
            padding: 15px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            border-radius: 8px;
        }
    </style>
</head>
<body>

<header>⭐ StarEvents – Make Your Moments Special</header>

<nav>
    <a href="#home">Home</a>
    <a href="#events">Events</a>
    <a href="#booking">Book Event</a>
    <a href="#testimonials">Testimonials</a>
</nav>

<!-- HOME -->
<section class="section" id="home">
    <h2>Welcome to StarEvents</h2>
    <p>We organize weddings, birthdays, corporate events, concerts, and much more.</p>
</section>

<!-- EVENTS -->
<section class="section" id="events">
    <h2>Our Event Packages</h2>

    <div class="events">
        <div class="event-card">
            <h3>Wedding Ceremony</h3>
            <p>Complete decoration + catering + photography</p>
            <strong>₹1,50,000</strong>
        </div>

        <div class="event-card">
            <h3>Birthday Party</h3>
            <p>Balloon decor + cake + games</p>
            <strong>₹25,000</strong>
        </div>

        <div class="event-card">
            <h3>Corporate Event</h3>
            <p>Stage setup + sound system + branding</p>
            <strong>₹80,000</strong>
        </div>

        <div class="event-card">
            <h3>Concert/Event Show</h3>
            <p>Stage + Lights + Crowd Management</p>
            <strong>₹3,00,000</strong>
        </div>
    </div>
</section>

<!-- BOOKING FORM -->
<section class="section" id="booking">
    <h2>Book Your Event</h2>

    <form id="bookingForm">
        <input type="text" id="name" placeholder="Your Name" required>
        <input type="text" id="eventType" placeholder="Event Type" required>
        <input type="date" id="date" required>
        <input type="number" id="guests" placeholder="Number of Guests" required>
        <button type="submit">Submit Booking</button>
    </form>

    <p id="bookMsg" style="color: green; font-weight: bold; margin-top: 15px;"></p>
</section>

<!-- TESTIMONIALS -->
<section class="section" id="testimonials">
    <h2>Client Testimonials</h2>

    <div id="testimonialList">
        <div class="testimonial">🌟 "Amazing experience! Our wedding was magical." – Priya</div>
        <div class="testimonial">🌟 "Their team managed everything for our office event!" – Rahul</div>
    </div>

    <h3>Add Your Testimonial</h3>

    <form id="testForm">
        <input type="text" id="review" placeholder="Write your feedback..." required>
        <button type="submit">Submit</button>
    </form>
</section>

<script>
    // Booking Form
    document.getElementById("bookingForm").addEventListener("submit", function(event) {
        event.preventDefault();

        let name = document.getElementById("name").value;
        let eve
