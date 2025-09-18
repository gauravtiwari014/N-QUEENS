var solveNQueens = function(n) {
    const result = [];
    const board = Array(n).fill().map(() => Array(n).fill('.'));

    const backtrack = (row, cols, diagonals1, diagonals2) => {
        if (row === n) {
            const solution = board.map(row => row.join(''));
            result.push(solution);
            return;
        }

        for (let col = 0; col < n; col++) {
            const diag1 = row - col;  // Diagonal (row - col)
            const diag2 = row + col;  // Diagonal (row + col)

            if (cols.has(col) || diagonals1.has(diag1) || diagonals2.has(diag2)) {
                continue;
            }

            board[row][col] = 'Q'; // Place queen
            cols.add(col);
            diagonals1.add(diag1);
            diagonals2.add(diag2);

            backtrack(row + 1, cols, diagonals1, diagonals2); // Move to the next row

            // Backtrack
            board[row][col] = '.';
            cols.delete(col);
            diagonals1.delete(diag1);
            diagonals2.delete(diag2);
        }
    };

    backtrack(0, new Set(), new Set(), new Set());  // Start with the first row
    return result;
};
