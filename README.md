# DeerClassics
Used to find classic novels for free in just seconds!

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Classic Library Scout</title>
    <style>
        :root {
            --bg: #0f172a;
            --card-bg: #1e293b;
            --text: #f8fafc;
            --accent: #38bdf8;
            --secondary: #94a3b8;
        }

        body {
            font-family: 'Inter', system-ui, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            padding: 2rem;
        }

        .container {
            width: 100%;
            max-width: 800px;
            text-align: center;
        }

        h1 {
            font-size: 2.5rem;
            margin-bottom: 0.5rem;
            background: linear-gradient(to right, #38bdf8, #818cf8);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        p.subtitle {
            color: var(--secondary);
            margin-bottom: 2rem;
        }

        .search-box {
            display: flex;
            gap: 10px;
            margin-bottom: 3rem;
        }

        input {
            flex: 1;
            padding: 1rem;
            border-radius: 8px;
            border: 1px solid #334155;
            background: var(--card-bg);
            color: white;
            font-size: 1rem;
            outline: none;
        }

        input:focus {
            border-color: var(--accent);
            box-shadow: 0 0 0 2px rgba(56, 189, 248, 0.2);
        }

        button {
            padding: 1rem 2rem;
            background-color: var(--accent);
            color: var(--bg);
            border: none;
            border-radius: 8px;
            font-weight: bold;
            cursor: pointer;
            transition: transform 0.2s;
        }

        button:hover {
            transform: translateY(-2px);
            filter: brightness(1.1);
        }

        #results {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            width: 100%;
        }

        .book-card {
            background: var(--card-bg);
            padding: 1.5rem;
            border-radius: 12px;
            text-align: left;
            border: 1px solid #334155;
            transition: border-color 0.3s;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .book-card:hover {
            border-color: var(--accent);
        }

        .book-title {
            font-size: 1.1rem;
            font-weight: bold;
            margin-bottom: 0.5rem;
            display: block;
        }

        .book-author {
            color: var(--secondary);
            font-size: 0.9rem;
            margin-bottom: 1.5rem;
        }

        .btn-read {
            text-decoration: none;
            color: var(--accent);
            font-size: 0.9rem;
            font-weight: 600;
            border: 1px solid var(--accent);
            padding: 0.5rem;
            text-align: center;
            border-radius: 6px;
            transition: all 0.3s;
        }

        .btn-read:hover {
            background: var(--accent);
            color: var(--bg);
        }

        .loader {
            color: var(--accent);
            font-weight: bold;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Classic Library Scout</h1>
    <p class="subtitle">Search the global public domain for free books.</p>

    <div class="search-box">
        <input type="text" id="searchInput" placeholder="Search by title or author (e.g. Sherlock Holmes)">
        <button onclick="performSearch()">Search</button>
    </div>

    <div id="results"></div>
</div>

<script>
    async function performSearch() {
        const query = document.getElementById('searchInput').value;
        const resultsArea = document.getElementById('results');
        
        if (!query) return;

        resultsArea.innerHTML = '<p class="loader">Scouring the archives...</p>';

        try {
            const response = await fetch(`https://gutendex.com/books/?search=${encodeURIComponent(query)}`);
            const data = await response.json();
            
            resultsArea.innerHTML = '';

            if (data.results.length === 0) {
                resultsArea.innerHTML = '<p>No free classics found for that search.</p>';
                return;
            }

            data.results.forEach(book => {
                const card = document.createElement('div');
                card.className = 'book-card';
                
                // Get best link (prefers HTML web view)
                const link = book.formats['text/html'] || book.formats['application/pdf'] || Object.values(book.formats)[0];
                const author = book.authors.length > 0 ? book.authors[0].name : "Unknown Author";

                card.innerHTML = `
                    <div>
                        <span class="book-title">${book.title}</span>
                        <div class="book-author">by ${author}</div>
                    </div>
                    <a href="${link}" target="_blank" class="btn-read">Read for Free</a>
                `;
                resultsArea.appendChild(card);
            });
        } catch (error) {
            resultsArea.innerHTML = '<p>Error connecting to database. Please try again.</p>';
        }
    }

    // Allow "Enter" key to search
    document.getElementById('searchInput').addEventListener('keypress', function (e) {
        if (e.key === 'Enter') performSearch();
    });
</script>

</body>
</html>
