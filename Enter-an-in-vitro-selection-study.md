## Step 1: Create `-ivsel.csv` under `worksheets/invitro_selection/` folder

Small trick: use https://www.chatpdf.com/ to help you to quickly locate the description of cell line, passage time length, etc.

Use any existing `*-ivsel.csv` as a template to create a worksheet that includes all information of an in vitro selection study:

- `RefName`: article name, should match `ref_name` in the lookup table [`tables/articles.csv`](https://github.com/hivdb/hivdb3-payload/tree/main/tables/articles.csv)
- `Regimen`: drug names separated by "+", should match `drug_name` in the lookup table [`tables/drugs.csv`](https://github.com/hivdb/hivdb3-payload/tree/main/tables/drugs.csv)
- `Cell line`: cell line used to culture the virus. Free text for now but may eventually be constrained by a lookup table.
- `Concentration`: drug concentration at the current passage/cumulative culture time. Should be a number followed by a unit (support: nM, µM, pM, and ng/ml; "uM" is also supported for convenient inputting). Use "+" to join multiple concentrations corresponding to the same order of multiple drugs listed in `Regimen`.
- `BaselineRefSeq`: A convenient column to specify the reference sequence of `Baseline mutations` since different papers may use different reference sequences (common choices: pNL4-3, HXB2, Consensus B). Check [`worksheets/isolates/baseline_isolates.csv`](https://github.com/hivdb/hivdb3-payload/tree/main/worksheets/isolates/baseline_isolates.csv) for all available reference sequences.
- `Strain`: The name of the initial strain (baseline isolate) at the start of cell culture.
- `Baseline mutations`: The mutations of `Strain` possessed when compared to `BaselineRefSeq`. Typically, a baseline isolate that is commonly used by multiple studies should be added to [`worksheets/isolates/baseline_isolates.csv`](https://github.com/hivdb/hivdb3-payload/tree/main/worksheets/isolates/baseline_isolates.csv). Mutations appeared in `BaselineRefSeq` should not be included in this column.
- `Experiment`: A free text column for distinguishing experiments shared the same factors (RefName, Regimen, Cell line, and Strain). Typically a number (1/2/3/4/...) or a combination of numbers and letters (1a/1b/1a1/1a2/1b1a/1b1b...). Combinations of numbers and letters are used for indicating relationships among a serial passage. For example, passage Y and Z are the two branches that derived from passage X, and the `experiment` column of passage X is 2. The `experiment` for Y and Z should be 2a and 2b. Passage Y1 and Y2 are the two branches derived from passage Y, then the `experiment` for Y1 and Y2 should be 2a1 and 2a2.
- `Passage`: An optional integer. When the `Delta mutations` are extracted, it indicates what the current passage is. It can be prefixed with a comparison symbol ">", "<", "=", or "~". "=" can be omitted.
- `Cumulative culture time`: An optional time length. When the `Delta mutations` are extracted, it indicates how many days/weeks/months the strain was cultured. It can be prefixed with a comparison symbol ">", "<", "=", or "~". "=" can be omitted. Use d/day, w/week, m/month, or ord/seq to represent "days", "weeks", "months," and "ordinal." The "ordinal" is a special unit used for knowing the orders of serial passage without knowing the exact/rough time of how long each passage took.
- `Gene`: The HIV gene that the drug class is mainly targeted for. For example, for NRTI and NNRTI, RT should be entered. Only one gene should be entered.
- `Delta mutations`: The developed mutations during the cell culture. Don't enter a mutation that already exists in `Baseline mutations` unless it is a part of mixtures.

## Step 2: update lookup tables

If there are any restricted values (`RefName`, `Regimen`, and `BaselineRefSeq`) used in step 1 but not presented in the lookup tables, corresponding rows must be added to following lookup tables:
- [`tables/articles.csv`](https://github.com/hivdb/hivdb3-payload/tree/main/tables/articles.csv)
- [`tables/drugs.csv`](https://github.com/hivdb/hivdb3-payload/tree/main/tables/drugs.csv)
- [`worksheets/isolates/baseline_isolates.csv`](https://github.com/hivdb/hivdb3-payload/tree/main/worksheets/isolates/baseline_isolates.csv)

## Step 3: subtype and Genbank information of `Strain`

For isolates that listed in step 1 `Strain` but not listed in `worksheets/isolates/baseline_isolates.csv`, subtype and Genbank information can be added to `worksheets/isolate_extracols.csv` table.

## Step 4: Generate CSV files

Run this command from [hivdb/hivdb3](https://github.com/hivdb/hivdb3) repository to automatically generate CSV files which can be imported to the database:

```shell
make payload
```
