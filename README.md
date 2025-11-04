# daa-la-2
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DNA Sequence Alignment | Dynamic Programming</title>

<style>
    body {
        font-family: "Segoe UI", sans-serif;
        background-color: #f3f4f6;
        margin: 0;
        padding: 0;
    }

    .container {
        max-width: 900px;
        margin: 50px auto;
        background: white;
        border-radius: 10px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
        padding: 30px 40px;
    }

    h1 {
        text-align: center;
        color: #1d3557;
        margin-bottom: 10px;
    }

    p.subtitle {
        text-align: center;
        color: #6c757d;
        margin-top: 0;
        margin-bottom: 40px;
    }

    label {
        font-weight: bold;
        display: block;
        margin-bottom: 6px;
        color: #333;
    }

    input[type="text"] {
        width: 100%;
        padding: 10px;
        border-radius: 8px;
        border: 1px solid #ccc;
        margin-bottom: 20px;
        font-size: 16px;
        font-family: monospace;
    }

    button {
        display: block;
        width: 100%;
        background-color: #1d3557;
        color: white;
        padding: 12px;
        font-size: 16px;
        border: none;
        border-radius: 8px;
        cursor: pointer;
        transition: 0.3s;
    }

    button:hover {
        background-color: #264653;
    }

    .result {
        margin-top: 30px;
        padding: 20px;
        background-color: #edf2f4;
        border-radius: 8px;
        font-family: monospace;
        font-size: 16px;
        white-space: pre-wrap;
        word-wrap: break-word;
    }

    .output-title {
        color: #2a9d8f;
        font-weight: bold;
        margin-bottom: 10px;
    }

    footer {
        text-align: center;
        margin-top: 40px;
        color: #6c757d;
        font-size: 14px;
    }
</style>
</head>

<body>
    <div class="container">
        <h1>DNA Sequence Alignment</h1>
        <p class="subtitle">Using Dynamic Programming (Edit Distance Algorithm)</p>

        <label for="seq1">Enter DNA Sequence 1:</label>
        <input type="text" id="seq1" placeholder="e.g. GATTACA">

        <label for="seq2">Enter DNA Sequence 2:</label>
        <input type="text" id="seq2" placeholder="e.g. GCATGCU">

        <button id="computeBtn">Compute Alignment</button>

        <div id="output" class="result" style="display:none;"></div>
    </div>

    <footer>
        Design and Analysis of Algorithms Project © 2025
    </footer>

<script>
// Attach event listener safely after page loads
document.getElementById("computeBtn").addEventListener("click", computeAlignment);

function computeAlignment() {
    const seq1 = document.getElementById("seq1").value.toUpperCase().trim();
    const seq2 = document.getElementById("seq2").value.toUpperCase().trim();
    const output = document.getElementById("output");

    if (!seq1 || !seq2) {
        alert("Please enter both DNA sequences.");
        return;
    }

    const m = seq1.length;
    const n = seq2.length;

    // Create DP table
    const dp = Array.from(Array(m + 1), () => Array(n + 1).fill(0));

    for (let i = 0; i <= m; i++) dp[i][0] = i;
    for (let j = 0; j <= n; j++) dp[0][j] = j;

    // Fill DP table
    for (let i = 1; i <= m; i++) {
        for (let j = 1; j <= n; j++) {
            if (seq1[i - 1] === seq2[j - 1])
                dp[i][j] = dp[i - 1][j - 1];
            else
                dp[i][j] = 1 + Math.min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]);
        }
    }

    // Backtrack to find alignment
    let i = m, j = n;
    let align1 = "", align2 = "";
    while (i > 0 && j > 0) {
        if (seq1[i - 1] === seq2[j - 1]) {
            align1 = seq1[i - 1] + align1;
            align2 = seq2[j - 1] + align2;
            i--; j--;
        } else if (dp[i][j] === dp[i - 1][j - 1] + 1) {
            align1 = seq1[i - 1] + align1;
            align2 = seq2[j - 1] + align2;
            i--; j--;
        } else if (dp[i][j] === dp[i - 1][j] + 1) {
            align1 = seq1[i - 1] + align1;
            align2 = "-" + align2;
            i--;
        } else {
            align1 = "-" + align1;
            align2 = seq2[j - 1] + align2;
            j--;
        }
    }

    while (i > 0) {
        align1 = seq1[i - 1] + align1;
        align2 = "-" + align2;
        i--;
    }

    while (j > 0) {
        align1 = "-" + align1;
        align2 = seq2[j - 1] + align2;
        j--;
    }

    // Calculate similarity percentage
    let matches = 0;
    for (let k = 0; k < align1.length; k++) {
        if (align1[k] === align2[k]) matches++;
    }
    const similarity = ((matches / align1.length) * 100).toFixed(2);

    // Display output
    output.style.display = "block";
    output.innerHTML = `
    <div class="output-title">Results:</div>
    Minimum Mutations Required: <b>${dp[m][n]}</b><br>
    Similarity: <b>${similarity}%</b><br><br>
    Sequence 1: ${align1}<br>
    Sequence 2: ${align2}
    `;
}
</script>
</body>
</html>
