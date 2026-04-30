/* Basic Reset */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    line-height: 1.6;
    background-color: #f4f4f4;
    color: #333;
}

.container {
    width: 90%;
    max-width: 1100px;
    margin: auto;
}

/* Header */
header {
    background: #2c3e50;
    color: #fff;
    padding: 40px 0;
    text-align: center;
}

header h1 {
    font-size: 2.5rem;
}

/* Navigation */
nav {
    background: #34495e;
    color: #fff;
}

.nav-links {
    display: flex;
    list-style: none;
    padding: 15px 0;
    justify-content: center;
}

.nav-links li {
    padding: 0 20px;
}

.nav-links a {
    color: #fff;
    text-decoration: none;
    font-weight: bold;
}

.nav-links a:hover {
    color: #1abc9c;
}

/* Main Layout */
.layout {
    display: flex;
    margin-top: 30px;
    gap: 30px;
}

/* Content Area */
.content {
    flex: 3;
}

.post {
    background: #fff;
    padding: 20px;
    margin-bottom: 20px;
    border-radius: 5px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.post h2 {
    color: #2c3e50;
}

.meta {
    font-size: 0.9rem;
    color: #777;
    margin-bottom: 15px;
}

.post-image {
    width: 100%;
    border-radius: 5px;
    margin-bottom: 15px;
}

button {
    display: inline-block;
    background: #1abc9c;
    color: #fff;
    padding: 10px 20px;
    border: none;
    cursor: pointer;
    border-radius: 3px;
    margin-top: 15px;
}

button:hover {
    background: #16a085;
}

/* Sidebar */
.sidebar {
    flex: 1;
}

.widget {
    background: #fff;
    padding: 20px;
    margin-bottom: 20px;
    border-radius: 5px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.widget h3 {
    margin-bottom: 15px;
    color: #2c3e50;
}

.widget ul {
    list-style: none;
}

.widget ul li {
    padding: 8px 0;
    border-bottom: 1px dotted #ccc;
}

.widget ul li a {
    text-decoration: none;
    color: #333;
}

.widget input[type="email"] {
    width: 100%;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 3px;
}

/* Footer */
footer {
    background: #2c3e50;
    color: #fff;
    text-align: center;
    padding: 20px 0;
    margin-top: 30px;
}

/* Mobile Responsive */
@media(max-width: 768px) {
    .layout {
        flex-direction: column;
    }
}
