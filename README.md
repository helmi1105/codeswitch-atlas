# CodeSwitch Atlas
A static interactive companion to DOI 10.1007/s40692-025-00378-7.

## Preview
Open index.html in your browser. Published data works offline. For the literature watch, serve the directory using `python -m http.server 8000` and visit http://localhost:8000.

## Publish for free
Create a public GitHub repository, upload the contents (including hidden .github directory), then enable Settings > Pages > Source: GitHub Actions. Run the Monthly literature watch workflow manually from Actions to populate candidates and deploy. Optionally add a free OpenAlex API key as repository secret OPENALEX_API_KEY. The workflow runs on the first day of each month; standard public GitHub runners and bounded OpenAlex queries are intended to remain within free limits. No paid API or LLM is required. API quota and platform terms may change.

## Scientific provenance
Published-data.json and the embedded copy in index.html reproduce selected numerical aggregates from Tables 1–5 and Figure 8; keyword group descriptions are sourced from pp. 930–932. Figure 8 values are transcribed, not original analysis files. 2025 ends on March 1. Topic -1 is the BERTopic outlier group, interpreted in the article. The exact annual publication series, complete 1,663-record catalog and weighted network edges require original exports. The paper PDF and publisher figures are not redistributed. Confirm author/publisher and database permissions before public release.

OpenAlex results are a separate bounded discovery stream (up to 300 results per query), not a replication or screened extension of the Web of Science review. Search strings differ from the original strategy; no inclusion judgments are made. The script replaces the candidate snapshot only after successful retrieval. The first run requires internet access; no live data are bundled. Do not combine counts with the published results. Review the search strategy before scholarly use.

Citation metadata follows the published author line (including Laymani). Verify author spelling with the publisher before deployment.

## Reproducibility

Original author-provided [Google Colab notebook](https://colab.research.google.com/drive/1bP7MGzOgJgZciHMWQNx_6uurjeyzswm1). The website links to this notebook from the header and Reproducibility section. Notebook execution and external sharing permissions have not been independently tested. Cite the published article when reusing its methodology or findings.
