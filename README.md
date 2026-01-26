# Ruby Metaprogramming Spreadsheet Handler

A sophisticated Ruby library designed for seamless interaction with Google Sheets and Excel files (.xlsx, .xls). This project leverages Ruby’s powerful **metaprogramming** capabilities to turn static spreadsheet data into an interactive, object-oriented structure.

## 🚀 Key Features

- **Dynamic Accessors**: Access columns as methods (e.g., `t.first_name`) and specific rows via cell values (e.g., `t.index.rn2310`).
- **Flexible Syntax**: Supports standard array indexing for both columns and rows: `t["Column Name"][1]`.
- **In-Place Updates**: Direct value assignment using indexers: `t["Price"][5] = 2000`.
- **Smart Data Filtering**: 
    - Automatic handling of **merged cells**.
    - Skips empty rows and ignores summary lines containing keywords like `total` or `subtotal`.
- **Advanced Operations**:
    - **Enumerable Integration**: Iterate through every cell in the table from left to right.
    - **Functional Math**: Statistical tools like `.sum` and `.avg` built directly into columns.
    - **Table Algebra**: SQL UNION-style addition (`t1 + t2`) and identical row subtraction (`t1 - t2`).
- **Functional Mapping**: Columns support `map`, `select`, and `reduce` (e.g., `t.Price.map { |cell| cell + 1 }`).

## 🛠 Tech Stack
- **Language**: Ruby
- **Gems**: `roo` (for underlying file parsing)
- **Concepts**: Singleton methods, `method_missing`, `respond_to_missing`, dynamic method definition.

## 📦 Requirements & Tasks Coverage

This implementation specifically covers the following architectural requirements:
1. **2D Array Export**: Convert the entire table to a matrix.
2. **Row Retrieval**: Direct access via `t.row(1)` returning array elements.
3. **Merging Support**: `roo` configurations ensure merged cells provide values to all applicable indices.
4. **Rich DSL**: Using `method_missing` to facilitate syntax like `t.column.identifier_value`.

## ⚙️ How it Works

### Metaprogramming Engine
The core of this library is the use of `define_singleton_method`. When a table is initialized, the library reads the headers and dynamically generates methods for the `Table` instance.
```ruby
# The code automatically defines methods based on spreadsheet headers
t = Table.new('primer.xlsx')
puts t.first_name # Returns the data in the "First Name" column
```

### Cell-Based Selection
Using `method_missing` inside the `Column` class allows for row lookup based on value.
```ruby
# Finding a specific student record by ID
row_index = t.id.rn2310 
```

## 📂 Project Structure
- `table.rb`: Core logic for managing spreadsheet loading, method generation, and table-wide operations.
- `column.rb`: Wrapper for individual columns providing functional programming support and math stats.
- `main.rb`: Demonstration script showcasing all library capabilities.

## 🔧 Installation & Usage

1. **Install dependencies**:
   ```bash
   gem install roo
   ```
2. **Run the demo**:
   ```bash
   ruby main.rb
   ```

## 📄 License
This project was developed for academic purposes as part of the Programming Languages / Ruby Metaprogramming module.
