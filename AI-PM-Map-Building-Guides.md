# Overwrite Init Demo

**Demo Video:** https://youtu.be/UI6GqnqoASQ

## Process Overview

For each init structure with a **RED concrete** in front of it (means hasn't been overwritten yet):

### Step-by-Step Instructions

1. **Navigate to map area**
   - Go to the map area where the structure will load
   - Stand on the **green block** in the init section
   - ⚠️ **Important:** This ensures we generate in-game exactly where it was copied from

2. **Load the structure**
   - Use `schem load` to load the init structure

3. **Prepare command block placement**
   - Break the center block and 1 block down
   - Place a **repeating command block** in the hole

4. **Configure command block**
   - Set the command block with: `function buildmart:check_structure_n`
     - Replace `n` with the structure number
   - Set the command block to **"Always active"**

5. **Patch the structure**
   - Patch the hole with the correct block above the command block

6. **Select and expand area**
   - Select corners with wand
   - Execute: `expand 1 down`
   - Execute: `expand 20 up`

7. **Save the overwritten structure**
   - Stand on the **GREEN block**
   - Overwrite the previous init structure with: `schem save init_n -f`
     - Replace `n` with the structure number

## Key Commands

| Command | Purpose |
|---------|---------|
| `function buildmart:check_structure_n` | Command block function (replace n with structure number) |
| `expand 1 down` | Expand selection downward |
| `expand 20 up` | Expand selection upward |
| `schem save init_n -f` | Save structure (replace n with structure number, -f forces overwrite) |

## Important Notes

- ⚠️ **RED concrete** = Structure hasn't been overwritten yet
- ✅ **GREEN block** = Correct position for generation and saving
- Always stand on the green block when loading and saving structures




# Overwrite Complete Demo

**Demo Video:** https://youtu.be/4arZT7UvMMs

## Process Overview

For each complete structure with a **RED concrete** in front of it (means hasn't been overwritten yet):

### Step-by-Step Instructions

1. **Navigate to map area**
   - Go to the map area where the structure will load
   - Stand on the **green block** in the complete section
   - ⚠️ **Important:** This ensures we generate in-game exactly where it was copied from

2. **Load the structure**
   - Use `schem load` to load the completed structure

3. **Select and expand area**
   - Select corners with wand
   - Execute: `expand 1 down`
   - Execute: `expand 20 up`

4. **Save the overwritten structure**
   - Stand on the **GREEN block**
   - Overwrite the previous complete structure with: `schem save complete_n -f`
     - Replace `n` with the structure number

## Key Commands

| Command | Purpose |
|---------|---------|
| `expand 1 down` | Expand selection downward |
| `expand 20 up` | Expand selection upward |
| `schem save complete_n -f` | Save structure (replace n with structure number, -f forces overwrite) |

## Important Notes

- ⚠️ **RED concrete** = Structure hasn't been overwritten yet
- ✅ **GREEN block** = Correct position for generation and saving
- Always stand on the green block when loading and saving structures
- This process is simpler than init structures since no command blocks are needed
