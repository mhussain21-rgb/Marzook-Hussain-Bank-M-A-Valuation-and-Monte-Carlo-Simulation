Group 5 final project: "How Much Is Too Much to Pay?" (BFST acquiring RRBI)
FINE 7180 Financial Modeling, Fall 2026, Prof. Ted Fee
Kyle Licameli, Marzook Hussain, Sarah Filo, Will England

Contents
  Group5_RRBI_BFST_Paper_vF.docx     Written report
  Group5_RRBI_BFST_Deck_vF.pptx      Presentation slides (with speaker notes)
  Group5_RRBI_BFST_Excel_Model.xlsx  Excel model: Summary, Inputs, Valuation, Merger Model, Sensitivities
  Python/                            Python analysis (beta regression and Monte Carlo simulation)
    market_prices/                   Notebook run with both banks at market prices (.ipynb and .html)
    ddm_values/                      Same notebook run with our DDM values (.ipynb and .html)
    */data/                          Cached inputs: SEC EDGAR company facts, FRED yields, Yahoo Finance prices
    */outputs/                       Tables (CSV), charts (PNG) and an Excel export written by the notebook
    requirements.txt                 Package versions used

The two notebooks are identical except for two parameters (RRBI_STANDALONE_PS and BFST_INTRINSIC_PS).

To re-run a notebook: keep its data/ folder next to it, install the packages in Python/requirements.txt,
then run all cells. With data/ present it runs offline and reproduces the numbers in the paper
(20,000 draws, seed 12345). Without data/ it downloads current data and the numbers will differ.
