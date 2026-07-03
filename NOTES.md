# ContosoPizza - Evidence Notes

## 1 Create a web API (ASP.NET Core controllers) evidence: existing content + additional record

### Existing pizza records (from `Services/PizzaService.cs`)
The in-memory list is seeded in the static constructor:

- Id = 1, Name = "Classic Italian", IsGlutenFree = false
- Id = 2, Name = "Veggie", IsGlutenFree = true

### Additional record added
- Id = 3, Name = "Pepperoni", IsGlutenFree = false

### Pizza controller routes (from `Controllers/PizzaController.cs`)
Controller route attribute is:
- `[Route("[controller]")]` => base path `/pizza`

Operations:
- GET  /pizza
- GET  /pizza/{id}
- POST /pizza
- PUT  /pizza/{id}
- DELETE /pizza/{id}

### Request/response evidence: `ContosoPizza.http`
`ContosoPizza.http` includes working examples and the expected status code comments:
- GET    /pizza/         => 200
- GET    /pizza/1       => 200
- GET    /pizza/999     => 404
- POST   /pizza/        => 201
- PUT    /pizza/2       => 204
- PUT    /pizza/1 (id mismatch) => 400
- DELETE /pizza/3       => 204
- DELETE /pizza/999     => 404

## 2 Working sales summary function (text copy for Part 2)

```csharp
using System.Globalization;
using System.Text;

namespace ContosoPizza.Services;

public static class SalesReportService
{
    /// <summary>
    /// Generates a simple sales summary report.
    ///
    /// Input assumption: each *.txt file in <paramref name="inputFolder"/> contains a sales total
    /// (optionally formatted as currency). The method sums the per-file totals and writes the
    /// formatted report to <paramref name="reportOutputFile"/>.
    /// </summary>
    public static void GenerateSalesSummaryReport(string inputFolder, string reportOutputFile)
    {
        if (string.IsNullOrWhiteSpace(inputFolder))
            throw new ArgumentException("Input folder is required.", nameof(inputFolder));
        if (string.IsNullOrWhiteSpace(reportOutputFile))
            throw new ArgumentException("Output file is required.", nameof(reportOutputFile));

        if (!Directory.Exists(inputFolder))
            throw new DirectoryNotFoundException($"Input folder not found: {inputFolder}");

        var txtFiles = Directory.GetFiles(inputFolder, "*.txt");

        decimal grandTotal = 0m;
        var details = new List<(string FileName, decimal Total)>();

        foreach (var filePath in txtFiles)
        {
            var fileName = Path.GetFileName(filePath);
            var raw = File.ReadAllText(filePath).Trim();

            decimal total = ParseMoney(raw);
            details.Add((fileName, total));
            grandTotal += total;
        }

        var sb = new StringBuilder();
        sb.AppendLine("Sales Summary");
        sb.AppendLine("----------------------------");
        sb.AppendLine($" Total Sales: {grandTotal.ToString(\"C\", CultureInfo.CurrentCulture)}");
        sb.AppendLine();
        sb.AppendLine(" Details:");

        foreach (var (fileName, total) in details.OrderBy(d => d.FileName))
        {
            sb.AppendLine($"  {fileName}: {total.ToString(\"C\", CultureInfo.CurrentCulture)}");
        }

        var outputDir = Path.GetDirectoryName(reportOutputFile);
        if (!string.IsNullOrWhiteSpace(outputDir) && !Directory.Exists(outputDir))
            Directory.CreateDirectory(outputDir);

        File.WriteAllText(reportOutputFile, sb.ToString());
    }

    private static decimal ParseMoney(string text)
    {
        if (string.IsNullOrWhiteSpace(text))
            return 0m;

        // Try as plain number first
        if (decimal.TryParse(text, NumberStyles.Number, CultureInfo.CurrentCulture, out var amount))
            return amount;

        // Try as currency
        if (decimal.TryParse(text, NumberStyles.Currency, CultureInfo.CurrentCulture, out amount))
            return amount;

        // Fallback: remove common currency symbols and retry
        var normalized = text
            .Replace("$", string.Empty)
            .Replace("€", string.Empty)
            .Replace("£", string.Empty)
            .Trim();

        if (decimal.TryParse(normalized, NumberStyles.Number, CultureInfo.CurrentCulture, out amount))
            return amount;

        return decimal.Parse(normalized, NumberStyles.Number, CultureInfo.InvariantCulture);
    }
}


