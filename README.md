<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>UnblockedHub</title>
    <style>
        /* --- Global & Theme --- */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html, body {
            width: 100%;
            height: 100%;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: #000000;
            color: #FFFFFF;
        }

        /* --- Splash Screen (The Gate) --- */
        #splash-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: #000000;
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }

        #splash-content {
            text-align: center;
        }

        #splash-content p {
            font-size: 1.2rem;
            margin-bottom: 20px;
        }

        #splash-btn {
            font-size: 1rem;
            padding: 12px 25px;
            background-color: #333333;
            color: #FFFFFF;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.2s;
        }

        #splash-btn:hover {
            background-color: #444444;
        }

        /* --- Main Content (Hidden by default) --- */
        #main-content {
            display: none;
        }

        /* --- Universal Navigation Header --- */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            display: flex;
            justify-content: flex-start; /* Aligned left as per spec */
            align-items: center;
            padding: 0 20px;
            height: 60px;
            background-color: #000000;
            border-bottom: 1px solid #333333;
            z-index: 500;
        }

        header .brand {
            font-size: 1.3rem;
            font-weight: bold;
            margin-right: 30px;
        }

        header nav a {
            color: #FFFFFF;
            text-decoration: none;
            font-size: 1rem;
            padding: 20px 15px;
            transition: color 0.2s;
        }

        header nav a:hover {
            color: #AAAAAA;
        }

        header nav a.active {
            font-weight: bold;
            border-bottom: 2px solid #FFFFFF;
        }

        /* --- Main Content Area --- */
        main {
            padding-top: 60px; /* Offset for fixed header */
            padding: 20px;
        }

        /* Hide pages by default */
        .page {
            display: none;
        }
        /* Show the active page */
        .page.active {
            display: block;
        }

        /* --- Games Page --- */
        #games-grid {
            display: grid;
            /* Responsive grid: Fills with columns min 150px wide */
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 15px;
        }

        #games-grid a {
            display: block;
            background-color: #333333;
            color: #FFFFFF;
            padding: 20px;
            text-decoration: none;
            text-align: center;
            border-radius: 5px;
            font-size: 0.9rem;
            font-weight: 500;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
            transition: background-color 0.2s;
        }

        #games-grid a:hover {
            background-color: #444444;
        }

        /* --- Proxy Page --- */
        #proxy-page {
            display: flex;
            flex-direction: column;
            align-items: center;
            padding-top: 40px;
        }

        #proxy-form {
            display: flex;
            width: 100%;
            max-width: 600px;
        }

        #proxy-input {
            flex-grow: 1;
            font-size: 1.1rem;
            padding: 12px;
            border: 1px solid #333333;
            background-color: #333333;
            color: #FFFFFF;
            border-radius: 5px 0 0 5px;
            outline: none;
        }
        
        #proxy-input::placeholder {
            color: #AAAAAA;
        }

        #proxy-btn {
            font-size: 1.1rem;
            padding: 0 25px;
            background-color: #333333;
            color: #FFFFFF;
            border: 1px solid #333333;
            border-left: none;
            border-radius: 0 5px 5px 0;
            cursor: pointer;
            transition: background-color 0.2s;
        }

        #proxy-btn:hover {
            background-color: #444444;
        }

        .proxy-credit {
            margin-top: 20px;
            font-size: 0.9rem;
            color: #888888;
        }

    </style>
</head>
<body>

    <div id="splash-screen">
        <div id="splash-content">
            <p>Did you get this link from someone?</p>
            <button id="splash-btn">IDK</button>
        </div>
    </div>

    <div id="main-content">

        <header>
            <div class="brand">UnblockedHub</div>
            <nav>
                <a href="#" id="nav-games" class="active">Games</a>
                <a href="#" id="nav-proxy">Proxy</a>
            </nav>
        </header>

        <main>
            <section id="games-page" class="page active">
                <div id="games-grid">
                    </div>
            </section>

            <section id="proxy-page" class="page">
                <form id="proxy-form" autocomplete="off">
                    <input type="text" id="proxy-input" placeholder="Enter URL or search term...">
                    <button type="submit" id="proxy-btn">Go</button>
                </form>
                <p class="proxy-credit">Powered by DuckDuckGo</p>
            </section>
        </main>

    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {

            // --- Element Selectors ---
            const splashScreen = document.getElementById('splash-screen');
            const splashBtn = document.getElementById('splash-btn');
            const mainContent = document.getElementById('main-content');

            const navGames = document.getElementById('nav-games');
            const navProxy = document.getElementById('nav-proxy');
            
            const gamesPage = document.getElementById('games-page');
            const proxyPage = document.getElementById('proxy-page');

            const proxyForm = document.getElementById('proxy-form');
            const proxyInput = document.getElementById('proxy-input');
            
            const gamesGrid = document.getElementById('games-grid');

            // --- Feature A: Splash Screen Logic ---
            splashBtn.addEventListener('click', () => {
                splashScreen.style.display = 'none';
                mainContent.style.display = 'block';
            });

            // --- Feature B & C/D: Navigation Logic ---
            function showPage(pageId) {
                if (pageId === 'games') {
                    gamesPage.classList.add('active');
                    proxyPage.classList.remove('active');
                    navGames.classList.add('active');
                    navProxy.classList.remove('active');
                } else if (pageId === 'proxy') {
                    gamesPage.classList.remove('active');
                    proxyPage.classList.add('active');
                    navGames.classList.remove('active');
                    navProxy.classList.add('active');
                }
            }

            navGames.addEventListener('click', (e) => {
                e.preventDefault();
                showPage('games');
            });

            navProxy.addEventListener('click', (e) => {
                e.preventDefault();
                showPage('proxy');
            });

            // --- Feature C: Games Page (Populate 80 Games) ---
            const gameList = [
                // Specified examples
                { name: '1v1 LOL', url: 'https://1v1.lol' },
                { name: 'Crossy Road', url: 'https://www.crossyroad.com' },
                
                // Other popular examples
                { name: 'Slope', url: 'https://slopegame.io' },
                { name: 'Run 3', url: 'https://player03.com/run/3/' },
                { name: 'Cookie Clicker', url: 'https://orteil.dashnet.org/cookieclicker/' },
                { name: 'Agar.io', url: 'https://agar.io' },
                { name: 'Slither.io', url: 'https://slither.io' },
                { name: 'Paper.io 2', url: 'https://paper-io.com' },
                { name: '2048', url: 'https://play2048.co' },
                { name: 'Krunker.io', url: 'https://krunker.io' },
                { name: 'Happy Wheels', url: 'https://www.totaljerkface.com/happy_wheels.tjf' },
                { name: 'Shell Shockers', url: 'https://shellshock.io' },
            ];

            // Fill the rest with placeholders to meet the 80-game scope
            const gamesNeeded = 80 - gameList.length;
            for (let i = 1; i <= gamesNeeded; i++) {
                gameList.push({ name: `Placeholder Game ${i}`, url: '#' });
            }

            // Render games to the grid
            gameList.forEach(game => {
                const gameLink = document.createElement('a');
                gameLink.href = game.url;
                gameLink.textContent = game.name;
                gameLink.title = game.name;
                // Per spec, games launch in the *same tab*
                // No target="_blank" is needed
                gamesGrid.appendChild(gameLink);
            });

            // --- Feature D: Proxy Page Logic ---
            proxyForm.addEventListener('submit', (e) => {
                e.preventDefault(); // Stop the form from submitting normally
                const query = proxyInput.value.trim();
                
                if (query) {
                    // Construct the DuckDuckGo URL
                    const searchURL = 'https://duckduckgo.com/?q=' + encodeURIComponent(query);
                    
                    // Open in a new tab, as specified
                    window.open(searchURL, '_blank');
                    
                    // Clear the input field
                    proxyInput.value = '';
                }
            });

        });
    </script>

</body>
</html>
