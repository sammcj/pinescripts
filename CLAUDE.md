# Pine Script Rules

- We write all pinescripts in version 6.
- 'shorttitle' values MUST be no more than 10 characters long.
- NEVER add comments or descriptions that simply state the script has been 'enhanced' or 'improved', if we have added new features simply update the feature list if it has one.

## Syntax Rules
- **Single-line function calls**: Never split function parameters across multiple lines. Write `line.new(x1=bar_index, y1=price, x2=bar_index+1, y2=price, color=color.red)` on ONE line.
- **Variable declarations**: Always use `var` for persistent variables that maintain state across bars. Without `var`, variables reset each bar.
- **Array initialisation**: Initialise arrays with `var array_name = array.new<type>()` to persist across bars.

## Function Execution
- **Call functions every bar**: To avoid "not executed on every bar" warnings, call functions outside conditionals and store results in dummy variables if needed.
- **Conditional logic**: Place heavy computations inside `if barstate.isconfirmed` to run once per completed bar, not every tick.

## Type Handling
- **No direct object comparison**: Cannot use `==` to compare objects (box, line, label). Compare their properties instead using getter functions.
- **Type casting**: Explicitly cast when needed: `int()`, `float()`, `bool()`. Pine Script doesn't auto-convert types.
- **Matrix/array access**: Always check bounds before accessing: `if index < array.size(arr)`.

## Memory Management
- **Delete old drawings**: Explicitly delete old lines/boxes/labels before creating new ones to avoid memory issues.
- **Array size limits**: Keep arrays manageable with `if array.size() > max then array.shift()`.

## Common Patterns
- **NA handling**: Use `not na(value)` checks before operations. Use `nz(value, default)` to provide defaults.
- **Colour transparency**: Use `color.new(base_color, transparency)` where transparency is 0-100.
- **Bar indexing**: Use `bar_index` for current bar, `[n]` for historical values (e.g., `close[1]` for previous close).

## Error Prevention
- **Division by zero**: Always guard divisions: `divisor != 0 ? numerator/divisor : 0`.
- **String operations**: Use `str.tostring()` to convert numbers to strings for display.
- **Plot limits**: Maximum 64 plots per script. Use lines/labels for additional visual elements.

## Performance
- **Limit calculations**: Process heavy computations only when `barstate.isconfirmed and bar_index > lookback_period`.
- **Table updates**: Update tables only on `barstate.islast` to avoid unnecessary redraws.

## Offline Documentation
The following Pine Script v6 usage docs are saved in $HOME/Downloads/markdownload/pinescript_v6/ for your reference:

pine-script-docs_concepts_alerts.md
pine-script-docs_concepts_bar-states.md
pine-script-docs_concepts_chart-information.md
pine-script-docs_concepts_inputs.md
pine-script-docs_concepts_libraries.md
pine-script-docs_language_built-ins.md
pine-script-docs_language_conditional-structures.md
pine-script-docs_language_execution-model.md
pine-script-docs_language_identifiers.md
pine-script-docs_language_loops.md
pine-script-docs_language_operators.md
pine-script-docs_language_type-system.md
pine-script-docs_language_user-defined-functions.md
pine-script-docs_language_variable-declarations.md
pine-script-docs_primer_first-indicator.md
pine-script-docs_primer_first-steps.md
pine-script-docs_visuals_backgrounds.md
pine-script-docs_visuals_bar-coloring.md
pine-script-docs_visuals_bar-plotting.md
pine-script-docs_visuals_colors.md
pine-script-docs_visuals_fills.md
pine-script-docs_visuals_levels.md
pine-script-docs_visuals_lines-and-boxes.md
pine-script-docs_visuals_overview.md
pine-script-docs_visuals_plots.md
pine-script-docs_visuals_tables.md
pine-script-docs_visuals_text-and-shapes.md
pine-script-docs_welcome.md
pine-script-docs_writing_limitations.md
pine-script-docs.md

## Misc

- Remember functional, concise, technical documentation is good - hyped up marketing style or self congratulatory documentation is bad.
- Always use British / Australian English spelling, no Americanisations.

## IMPORTANT

- You MUST update the relevant markdown document when adding or changing features in a pinescript.
