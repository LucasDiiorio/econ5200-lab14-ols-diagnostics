# econ5200-lab14-ols-diagnostics
OLS Diagnostics: Robust and Clustered Standard Errors

Objective

I examined how heteroskedasticity, clustered errors, and influential observations affect OLS estimates and statistical inference.

Methodology

Simulated 500 samples with heteroskedastic errors and compared confidence interval coverage using classical, HC1, and HC3 standard errors.

Simulated 300 samples with correlated errors across employees within 40 firms and compared classical, HC3, and cluster-robust standard errors.

Compared six covariance estimators using a regression with 960 complete observations.

Used leverage, studentised residuals, and Cook's distance to identify influential observations.

Used a diagnostics module to recommend covariance estimators based on the research design.

Wrote a prompt asking AI to generate a reusable standard error function and verified its results against statsmodels.

Key Findings

Under heteroskedasticity, classical confidence interval coverage was 92.4%, compared to 94.2% for HC1 and 94.4% for HC3.

With errors shared within firms, HC3 coverage was only 50.3%, while clustering by firm restored coverage to 93.7%.

Clustering increased the standard error for x from 0.02576 to 0.08644.

I identified three planted observations using regression diagnostics. One influential observation was primarily responsible for moving the estimated slope from 1.4927 to 1.4468.

My AI-generated function passed after one round of prompting. All 18 standard errors matched statsmodels exactly on both the original and renamed datasets.

I learned that covariance estimators should be selected based on the research design and that influential observations should be investigated rather than automatically removed.
