
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Travel Explorer</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background:  #87CEEB
    color: #333;
}

header {
    background: #0077b6;
    color: white;
    padding: 20px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

header h1 {
    font-size: 27px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
    font-weight: bold;
}

.hero {
    height: 450px;
    background: linear-gradient(#0005,#0007),
    url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e')
    center/cover;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    color: white;
    padding: 20px;
}

.hero h2 {
    font-size: 45px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 19px;
}

.search {
    text-align: center;
    padding: 35px 15px;
}

.search input {
    padding: 13px;
    width: 280px;
    border: 1px solid #ccc;
    border-radius: 5px;
}

button {
    padding: 13px 22px;
    background: #ff8500;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

button:hover {
    background: #e76f00;
}

section {
    padding: 35px 7%;
}

h2 {
    text-align: center;
    margin-bottom: 25px;
    color: #0077b6;
}

.places {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(230px,1fr));
    gap: 22px;
}

.card {
    background: white;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 3px 12px #0002;
    text-align: center;
    padding-bottom: 20px;
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
}

.card h3 {
    margin: 15px;
}

.card p {
    margin: 10px;
}

.booking {
    background: white;
    max-width: 550px;
    margin: auto;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 3px 12px #0002;
}

.booking input, .booking select {
    width: 100%;
    padding: 12px;
    margin: 10px 0;
    border: 1px solid #ccc;
    border-radius: 5px;
}

.booking button {
    width: 100%;
}

footer {
    background: #023e8a;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 30px;
}

@media(max-width:600px) {
    header {
        justify-content: center;
        gap: 15px;
    }

    nav {
        text-align: center;
    }

    .hero h2 {
        font-size: 30px;
    }
}
</style>
</head>

<body>

<header>
    <h1>✈ Travel Explorer</h1>
    <nav>
        <a href="#home">Home</a>
        <a href="#destinations">Places</a>
        <a href="#booking">Booking</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<div class="hero" id="home">
    <div>
        <h2>Explore The World</h2>
        <p>Discover beautiful places and enjoy your journey!</p>
        <br>
        <a href="#destinations">
            <button>Explore Now</button>
        </a>
    </div>
</div>

<section class="search">
    <h2>Find Your Destination</h2>
    <input type="text" id="searchInput"
    placeholder="Enter destination name...">
    <button onclick="searchPlaces()">Search</button>
</section>

<section id="destinations">
    <h2>Popular Destinations</h2>

    <div class="places" id="places">

        <div class="card" data-name="Goa">
            <img src="https://images.unsplash.com/photo-1512343879784-a960bf40e7f2">
            <h3>Goa</h3>
            <p>Beautiful beaches and sunsets.</p>
            <p><b>₹5,000 / person</b></p>
            <button onclick="bookPlace('Goa')">Book Now</button>
        </div>

        <div class="card" data-name="Manali">
            <img src="https://images.unsplash.com/photo-1626621341517-bbf3d9990a23">
            <h3>Manali</h3>
            <p>Enjoy mountains and snowfall.</p>
            <p><b>₹8,000 / person</b></p>
            <button onclick="bookPlace('Manali')">Book Now</button>
        </div>

        <div class="card" data-name="Kerala">
            <img src="https://images.unsplash.com/photo-1602216056096-3b40cc0c9944">
            <h3>Kerala</h3>
            <p>Experience nature and backwaters.</p>
            <p><b>₹7,000 / person</b></p>
            <button onclick="bookPlace('Kerala')">Book Now</button>
        </div>

        <div class="card" data-name="Jaipur">
            <img src="https://images.unsplash.com/photo-1599661046827-dacff0c0f09a">
            <h3>Jaipur</h3>
            <p>Explore forts and royal palaces.</p>
            <p><b>₹6,000 / person</b></p>
            <button onclick="bookPlace('Jaipur')">Book Now</button>
        </div>
 <div class="card" data-name="Anakapalli">
            <img src=<img width="381" height="524" alt="akp 2" src="https://github.com/user-attachments/assets/002b4cfb-761a-4d9d-a43a-f09041d050cd" />

            <h3>Anakapalli</h3>
            <p>Explore forts and royal palaces.</p>
            <p><b>₹9,000 / person</b></p>
            <button onclick="bookPlace('Anakapalli')">Book Now</button>
        </div>

    </div>
</section>

<section id="booking">
    <h2>Book Your Trip</h2>

    <div class="booking">
        <form id="bookingForm">

            <input type="text" id="name"
            placeholder="Enter your name" required>

            <input type="email" id="email"
            placeholder="Enter your email" required>

            <select id="destination" required>
                <option value="">Select Destination</option>
                <option>Goa</option>
                <option>Manali</option>
                <option>Kerala</option>
                <option>Jaipur</option>
                 <option>Anakapalli</option>
                
            </select>

            <input type="date" id="date" required>

            <input type="number" id="people"
            placeholder="Number of travellers"
            min="1" max="20" required>

            <button type="submit">Confirm Booking</button>

        </form>
    </div>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p style="text-align:center">
        Email: travelexplorer@example.com<br><br>
        Phone: +91 9876543210
    </p>
</section>

<footer>
    <p>© 2026 Travel Explorer | All Rights Reserved</p>
    <p>Explore More. Travel More. Enjoy More!</p>
</footer>

<script>
function searchPlaces() {
    let input = document.getElementById("searchInput")
        .value.toLowerCase().trim();

    let cards = document.querySelectorAll(".card");

    cards.forEach(card => {
        let name = card.dataset.name.toLowerCase();

        card.style.display =
            name.includes(input) ? "block" : "none";
    });
}

function bookPlace(place) {
    document.getElementById("destination").value = place;

    document.getElementById("booking").scrollIntoView({
        behavior: "smooth"
    });
}

document.getElementById("bookingForm")
.addEventListener("submit", function(event) {

    event.preventDefault();

    let name = document.getElementById("name").value;
    let destination = document.getElementById("destination").value;
    let date = document.getElementById("date").value;
    let people = document.getElementById("people").value;

    let booking = {
        name: name,
        destination: destination,
        date: date,
        people: people
    };

    let bookings = JSON.parse(
        localStorage.getItem("travelBookings") || "[]"
    );

    bookings.push(booking);

    localStorage.setItem(
        "travelBookings",
        JSON.stringify(bookings)
    );

    alert(
        "Booking request saved successfully!\n" +
        "Name: " + name +
        "\nDestination: " + destination +
        "\nTravellers: " + people
    );

    this.reset();
});
</script>

</body>
</html>
