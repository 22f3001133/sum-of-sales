# Sales Summary Dashboard

This is a simple, single-page web application designed to fetch and process sales data from a CSV file, displaying the total sales summary.

## Features

*   Fetches `data.csv` from the same directory.
*   Parses the CSV to extract and sum values from the 'sales' column.
*   Displays the total sales in a prominent section.
*   Dynamic title updates with a customizable seed.
*   Built with a responsive design using Tailwind CSS.
*   Single-file deployment for ease of use.

## How to Use

1.  **Place `data.csv`:** Ensure your `data.csv` file (containing a 'sales' column) is in the same directory as `index.html`.
2.  **Open `index.html`:** Simply open `index.html` in your web browser.

The application will automatically fetch `data.csv`, calculate the total sales, and display it.

## File Structure

*   `index.html`: The main application file, including HTML, CSS (Tailwind CDN), and JavaScript logic.
*   `data.csv`: The sales data file (must contain a 'sales' column).
*   `README.md`: This file.
*   `LICENSE`: The MIT License for this project.

## Development

The application is built using plain JavaScript for data fetching and processing, and Tailwind CSS for styling. It's designed to be lightweight and self-contained.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.