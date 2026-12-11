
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
 <div class="card" data-name="anakapalli">
            data:image/jpeg;base64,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
            <h3>anakapalli</h3>
            <p>Explore forts and royal palaces.</p>
            <p><b>₹9,000 / person</b></p>
            <button onclick="bookPlace('anakapalli')">Book Now</button>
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
                 <option>anakapalli</option>
                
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
