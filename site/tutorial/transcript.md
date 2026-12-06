# Financial Risk and Control — Ground-up tutorial

Yuhao Li · Michael (Kokoro am_michael) · 47:01 · 9 chapters · 1080p / 30 fps

An illustrated walkthrough of the completed study. Worked examples and schematic diagrams are explicitly distinguished from saved experimental evidence. No new experiments were run for this production.

Captions use measured sentence boundaries; balanced phrase chunks inside long sentences use proportional text timing rather than forced word alignment. The video includes burned captions and a selectable English subtitle track, with matching SRT and WebVTT files.

## Chapters

- 0:00 — [From prediction to a financial decision](https://github.com/HowardLiYH/financial-risk-control/releases/download/full-tutorial-2026-12-06-v2/chapter-01.mp4)
- 2:02 — [Prices, returns and the quantity we predict](https://github.com/HowardLiYH/financial-risk-control/releases/download/full-tutorial-2026-12-06-v2/chapter-02.mp4)
- 5:27 — [The shared forecast and residual specialists](https://github.com/HowardLiYH/financial-risk-control/releases/download/full-tutorial-2026-12-06-v2/chapter-03.mp4)
- 15:22 — [Forecast loss and how the router learns](https://github.com/HowardLiYH/financial-risk-control/releases/download/full-tutorial-2026-12-06-v2/chapter-04.mp4)
- 20:52 — [Construct the synthetic financial worlds](https://github.com/HowardLiYH/financial-risk-control/releases/download/full-tutorial-2026-12-06-v2/chapter-05.mp4)
- 26:19 — [From marginal variances to portfolio covariance](https://github.com/HowardLiYH/financial-risk-control/releases/download/full-tutorial-2026-12-06-v2/chapter-06.mp4)
- 29:54 — [Derive the constrained risk decision](https://github.com/HowardLiYH/financial-risk-control/releases/download/full-tutorial-2026-12-06-v2/chapter-07.mp4)
- 39:33 — [From a diagnostic to a continuous account](https://github.com/HowardLiYH/financial-risk-control/releases/download/full-tutorial-2026-12-06-v2/chapter-08.mp4)
- 42:17 — [Read the historical evidence and its limits](https://github.com/HowardLiYH/financial-risk-control/releases/download/full-tutorial-2026-12-06-v2/chapter-09.mp4)

## 1. From prediction to a financial decision

Source: Current paper §§1–2; completed empirical study

### 0:00 — Four questions, not one

Worked illustration • not new market evidence

$$
\text{share}\to\text{specialize}\to\text{decide}\to\text{execute}
$$

Welcome to Financial Risk and Control, a ground-up walkthrough of Yuhao Li’s completed research project. Does sharing information improve a forecast? Do specialists improve it further? Does a better forecast lead to a better decision? And does that decision help an executed account? Each question requires its own evidence.

$$
\text{variance prediction}\ \neq\ \text{return-direction prediction}
$$

We forecast variability, not whether the next return is positive. A model can estimate large price fluctuations and still have no skill about their direction. We will derive the risk target, build the shared and routed predictor, explain the synthetic tests, then follow the historical forecasts into two different evaluations. The study’s financial routing increment is inconclusive.

### 0:58 — What the papers contribute

Worked illustration • not new market evidence

$$
\text{HAR base}+\text{residual experts}+\text{context gate}
$$

HAR comes from Corsi’s heterogeneous autoregressive approach to volatility. Classical mixture-of-experts work by Jacobs and by Jordan and Jacobs supplies input-dependent combination. Sparse MoE and DeepSeekMoE motivate conditional computation and shared contributions. These are architectural precedents, not evidence that the resulting financial model is profitable.

$$
\text{forecast-trained}\ \longrightarrow\ \text{decision-evaluated}
$$

The manuscript also discusses closer residual-mixture studies, volatility management and decision-focused prediction. Our models are trained for forecast loss, then evaluated on induced decisions. They do not optimize a multi-period trading objective. Citations and the literature access limitations are linked in the transcript; we do not claim the first residual mixture or the first forecast-to-portfolio comparison.


## 2. Prices, returns and the quantity we predict

Source: Paper §3.1; native target and causal clocks

### 2:02 — Prices become log returns

Worked illustration • not new market evidence

$$
r_t=\log P_t-\log P_{t-1}=\log(P_t/P_{t-1})
$$

A price is a level. A return measures a change relative to an earlier level. For positive prices, the log return is the natural logarithm of their ratio. If a price moves from one hundred to one hundred one, the log return is about zero point zero zero nine nine five, close to a one percent simple return.

$$
P_0=100,\ P_1=101,\ P_2=100:\quad r_1+r_2=0
$$

If the price then returns to one hundred, the second log return cancels the first. That tells us the net movement was zero. It does not mean nothing happened. The path moved up and down, which is important when measuring realized variability.

### 2:49 — Squaring preserves the fluctuations

Worked illustration • not new market evidence

$$
Y_t=\sum_{j=1}^{24}r_{t,j}^{\,2}
$$

The next-day target is the sum of twenty-four hourly squared log returns. Squaring prevents positive and negative movements from cancelling. It also gives larger movements more weight. Twenty-four returns require twenty-five valid price endpoints. The study retains jumps, requires valid native activity, and does not interpolate missing prices.

$$
2[\log(1.01)]^2\approx0.0001980
$$

In the two-return illustration, the sum of returns is zero but the sum of squared returns is approximately zero point zero zero zero one nine eight. This is a realized variance proxy. It is not the sample variance formula with its mean subtraction and divisor, and it is not the unobserved conditional variance itself.

### 3:43 — Variance and standard deviation have different units

Worked illustration • not new market evidence

$$
v=0.0004\quad\Rightarrow\quad\sqrt v=0.02=2\%
$$

Variance uses squared return units. Its square root, standard deviation or volatility, returns to return units. A daily variance of zero point zero zero zero four corresponds to two percent daily standard deviation. Multiplying exposure by two multiplies standard deviation by two but variance by four.

$$
\operatorname{Var}(sR)=s^2\operatorname{Var}(R)
$$

This identity follows because subtracting the mean and squaring also squares the constant s. It will explain the square root in the exposure formula later. For now distinguish the noisy realized target Y, the positive forecast v, and the future variability we are trying to summarize.

### 4:34 — The clock prevents future information leakage

Worked illustration • not new market evidence

$$
\text{features end at }t-1\mathrm h;\quad\text{decision at }t
$$

A forecast can use only information admitted before the decision time. In this implementation, features end one hour before the daily origin, and modeled availability includes a five-minute delay. A timestamp written on a market bar is not by itself proof that the bar was available at that moment.

$$
\text{label maturity}=t+24\mathrm h+5\mathrm{min}
$$

The target contains the next twenty-four hours, so its label matures only after that horizon and the availability delay. Fitting requires strictly mature labels. The historical archive’s actual receipt time is a separate concept. These timing rules enforce the modeled information contract; they do not reconstruct every real historical network delay.


## 3. The shared forecast and residual specialists

Source: Paper §3; Corsi 2009; classical MoE and shared experts

### 5:27 — HAR: summarize several time scales

Worked illustration • not new market evidence

$$
x=(\log\overline L_1,\log\overline L_7,\log\overline L_{30})
$$

Let L be trailing twenty-four-hour realized variance ending before the decision. The three HAR features summarize means over the last one, seven and thirty daily origins, then take logarithms. The mean is taken before the logarithm. That is different from averaging logged values. A small positive floor handles the logarithm’s domain.

$$
\text{local slopes}\quad\leftrightarrow\quad\text{pooled slopes}
$$

Local HAR fits separate assets. The pooled baseline shares slopes and uses penalized asset intercepts. This lets several instruments contribute information about common relationships while retaining level differences. Training-only standardization, ridge regularization and residual smearing are part of the actual positive-forecast pipeline. Shared information is already a strong baseline before adding experts.

### 6:29 — Calculate the three HAR summaries

Worked illustration • not new market evidence

$$
L_{\rm latest}=0.0004;\quad6\text{ earlier values}=0.0001;\quad23\text{ older values}=0.0002
$$

Use thirty illustrative past daily-origin variance measurements. The latest is zero point zero zero zero four. The preceding six are each zero point zero zero zero one. The twenty-three before those are each zero point zero zero zero two. These windows overlap: the latest value belongs to all three averages.

$$
\overline L_1=0.0004,\quad\overline L_7=\frac{0.0004+6(0.0001)}7\approx0.000142857
$$

The one-day summary is simply the latest value. For seven days, add the latest value and the six preceding values, obtaining zero point zero zero one. Divide by seven. The result is about zero point zero zero zero one four two eight five seven.

$$
\overline L_{30}=\frac{0.001+23(0.0002)}{30}\approx0.000186667
$$

For thirty days, add the older twenty-three measurements to the same seven-day total. The sum is zero point zero zero five six. Divide by thirty. Only then take the natural logarithm of each average to obtain the three feature coordinates. This preserves the distinction between log of an average and average of logs.

### 7:43 — From training statistics to a shared forecast

Worked illustration • not new market evidence

$$
\widetilde x_j=(x_j-\mu_j)/\sigma_j,\quad x_j=-8,\ \mu_j=-9,\ \sigma_j=0.5\Rightarrow\widetilde x_j=2
$$

The model standardizes each logged feature using a mean and scale fitted on mature training data. Subtract the training mean, then divide by its training standard deviation. In this illustration, negative eight minus negative nine is one; dividing by one half gives two. Test observations never recompute these training statistics. A constant training feature uses a safe unit scale.

$$
m_{t,a}=\beta_0+\beta^\top\widetilde x_t+\alpha_a
$$

The pooled HAR model predicts log variance using common slopes beta and an asset-specific intercept adjustment alpha. Local HAR fits separate assets instead. The shared slopes let data from several assets inform the same relationship; the intercept allows a persistent level difference.

$$
\tfrac1n\sum_t(\log Y_t-m_{t,a})^2+0.01\|\beta\|^2+0.1\sum_a\alpha_a^2
$$

Ridge fitting minimizes mean squared log-target error plus quadratic penalties. The frozen implementation penalizes common slopes with zero point zero one and asset adjustments with zero point one; the global intercept is unpenalized. Squaring large coefficients makes them costly. This is a training objective, not an additional prediction-time term. A tiny positive floor is applied before taking logs of targets.

$$
\beta_0=-8.3,\ \beta=(0.2,0.1,-0.1),\quad\widetilde x=(2,0,1),\ \alpha_a=0:\quad m=-8
$$

For arithmetic, assume these fitted coefficients rather than estimating new ones. The slope contribution is zero point four plus zero minus zero point one. Add the intercept negative eight point three and the zero asset adjustment. The predicted log level is negative eight. We still need to explain the conversion back to positive variance.

### 9:39 — Why exponentiation includes a smearing factor

Worked illustration • not new market evidence

$$
\log Y=m+e\quad\Rightarrow\quad Y=e^m e^e
$$

A log-space residual e becomes a multiplicative factor after exponentiation. Even if residuals average to zero, their exponentials need not average to one. Exponentiating only the fitted log level therefore need not reproduce the arithmetic scale of the target.

$$
e_1=\log2,\ e_2=-\log2:\quad S=\tfrac12(e^{e_1}+e^{e_2})=\tfrac12(2+0.5)=1.25
$$

The implementation estimates a smearing factor from training residuals, with numerical clipping for extreme values. For two illustrative residuals, positive and negative log two, the residual mean is zero but the exponential mean is one point two five. This simple example explains why the correction is not automatically one.

$$
v^0=e^m S=e^{-8}(1.25)\approx0.00041933
$$

Multiply the exponentiated fitted log level by the training smearing factor. With our previous negative-eight log prediction, this gives approximately zero point zero zero zero four one nine three three. The implementation finally clips to its positive variance bounds. This empirical scale correction is not a guarantee of calibration under a changing distribution.

### 10:57 — Correct the baseline in log-variance space

Worked illustration • not new market evidence

$$
\widetilde x=(1,x^\top)^\top\in\mathbb R^4,\quad\rho_k=3\tanh(\theta_k^\top\widetilde x/3)
$$

Each of three residual experts has four coefficients: an intercept and three feature weights. Its weighted sum passes through a scaled tanh. Since tanh lies between negative one and one, each correction lies between negative three and three. These are corrections to log variance, not three independent probability distributions.

$$
\hat v=v^0e^\delta\quad\text{before final clipping}
$$

The positive shared forecast is v zero. Add the mixture correction delta to its logarithm, then exponentiate. Algebraically this multiplies the baseline by exponential of delta. A correction of log two doubles the variance forecast. A correction of zero leaves it unchanged. The implementation also clips final log variance between log ten to the negative twelve and log ten.

### 11:55 — A context-dependent weighted correction

Worked illustration • not new market evidence

$$
a_k=u_k^\top\widetilde c,\quad g_k=\frac{e^{a_k}}{\sum_{j=1}^3e^{a_j}},\quad\delta=\sum_k g_k\rho_k
$$

The router reads context rather than hidden true regimes. Context contains two log-variance ratios, age information and asset-class indicators. Adding an intercept gives ten router inputs. Each logit is a weighted sum; softmax makes three positive weights adding to one. Delta is their weighted average of the bounded corrections.

$$
3\times4+3\times10=42\text{ correction parameters}
$$

The experts contribute twelve parameters and the router thirty, for forty-two correction parameters. The common shared model is additional. The direct-context control uses forty-three correction parameters and the same information. Uniform experts have only twelve, so that is a smaller control. A fair comparison must state these differences, not merely count three boxes in a diagram.

### 12:54 — Turn logits into actual gate weights

Worked illustration • not new market evidence

$$
a=(\log6,\log3,\log1)\quad\Rightarrow\quad e^a=(6,3,1)
$$

A logit is a real score before normalization, not yet a probability. Choose three illustrative scores: log six, log three and log one. Exponentiating returns six, three and one. The trained context router supplies scores in practice; we choose these values only to make the arithmetic transparent.

$$
Z=6+3+1=10,\qquad g=(6/10,3/10,1/10)=(0.6,0.3,0.1)
$$

Add the three positive values to obtain the normalizing total ten. Divide each value by ten. The resulting weights are positive and sum to one. Adding the same constant to every logit changes neither weight because the common exponential factor cancels. Subtracting the largest logit is the implementation’s numerically stable version of that identity.

$$
\delta=0.6\rho_0+0.3\rho_1+0.1\rho_2
$$

These are the weights used in the next worked correction. All three residual heads contribute to this soft mixture. A large weight means a large coefficient in this combination; useful economic specialization still requires comparative evidence.

### 14:08 — Calculate one mixture forecast

Worked illustration • not new market evidence

$$
g=(0.6,0.3,0.1),\quad\rho=(0.2,-0.1,0.4)
$$

For a worked example, suppose the gate weights are zero point six, zero point three and zero point one. They sum to one. Suppose the three log-variance corrections are zero point two, negative zero point one and zero point four. Multiply each correction by its weight, then add.

$$
\delta=0.12-0.03+0.04=0.13,\quad\hat v=0.0004e^{0.13}\approx0.00045553
$$

The mixture correction is zero point one three. A baseline variance of zero point zero zero zero four becomes approximately zero point zero zero zero four five five five three. The associated standard deviation rises from two percent to about two point one three four percent. This is not the arithmetic average of three variance forecasts.

$$
\sqrt{\hat v}\approx0.021343\quad\text{versus}\quad\sqrt{v^0}=0.02
$$

Notice the separate roles of the exponential and square root. The exponential converts a log-variance correction into a multiplicative variance adjustment. The square root converts variance to standard deviation. Confusing these transformations would change the financial decision.


## 4. Forecast loss and how the router learns

Source: Paper §3.2–3.3; QLIKE and complete-path derivatives

### 15:22 — Why use QLIKE?

Worked illustration • not new market evidence

$$
\ell(v,y)=\log v+\frac yv,\quad v>0,\ y\ge0
$$

Absolute QLIKE combines log forecast variance and realized variance divided by forecast variance. A forecast that is too small can make the ratio term large. A forecast that is too large increases the logarithm. The absolute loss can be negative; that is not an error. What matters in a matched comparison is the loss difference.

$$
Q(v,y)=\frac yv-\log\!\left(\frac yv\right)-1\quad(y>0)
$$

For positive realized targets we can subtract the target-dependent constant log y plus one. This gives normalized QLIKE, which is zero when v equals y and nonnegative otherwise. Subtracting a common target-only constant preserves rankings on the same observations. At zero targets the normalized expression is undefined, so absolute QLIKE is required.

### 16:22 — Plot the normalized loss in ratio coordinates

Worked illustration • not new market evidence

$$
\ell(v,y)-(\log y+1)=\log v-\log y+y/v-1
$$

For a fixed positive target y, subtract log y plus one from absolute QLIKE. The subtraction depends on the outcome, not the forecast, so it preserves forecast comparisons on the same observations. Use log v minus log y equals negative log of y over v.

$$
r=y/v>0,\quad Q=r-\log r-1,\quad Q(1)=0
$$

Now the horizontal axis is the dimensionless ratio r, realized variance divided by forecast variance. This blue curve is normalized QLIKE, not absolute QLIKE. At ratio one, log one is zero and the loss is zero. The derivative one minus one over r changes sign there, giving the minimum.

$$
r=4:\quad Q=4-\log4-1\approx1.614
$$

At ratio four, the normalized loss is about one point six one four. The dot marks exactly that ratio. We will introduce the separate decision-loss curve only after deriving the portfolio decision later in the tutorial.

### 17:29 — Differentiate in log-variance space

Worked illustration • not new market evidence

$$
s=\log v,\quad v=e^s,\quad\ell=s+ye^{-s}
$$

The model naturally outputs a log-variance correction, so differentiate with respect to s, the logarithm of v. Substitute v equals exponential of s. The loss becomes s plus y times exponential of negative s. Its derivative is one minus y times exponential of negative s.

$$
\frac{\partial\ell}{\partial s}=1-\frac yv
$$

If the observed target is larger than the forecast, this derivative is negative. A descent step can therefore increase log variance. If the target is smaller, the derivative is positive and descent can decrease it. This is a gradient for the realized training example, not proof that its noisy target equals the true conditional variance.

### 18:20 — Derive the gate derivative

Worked illustration • not new market evidence

$$
Z=\sum_i e^{a_i},\quad\frac{\partial g_k}{\partial a_j}=\frac{\mathbf1[k=j]e^{a_k}Z-e^{a_k}e^{a_j}}{Z^2}=g_k(\mathbf1[k=j]-g_j)
$$

Softmax is an exponential divided by the sum of exponentials. Apply the quotient rule: if k equals j, both numerator and denominator change; otherwise only the denominator changes. Collecting those cases gives the displayed derivative. The indicator is one for equal indices and zero otherwise.

$$
\frac{\partial\delta}{\partial a_j}=\sum_k\rho_k g_k(\mathbf1[k=j]-g_j)=g_j(\rho_j-\delta)
$$

Differentiate the weighted correction. The indicator term picks out rho j times g j. The remaining sum is g j times the whole mixture correction. Subtracting gives g j times rho j minus delta. The router compares a specialist correction with the mixture it is currently producing.

$$
\frac{\partial\ell}{\partial u_j}=(1-y/v)g_j(\rho_j-\delta)\widetilde c
$$

Finally use the chain rule through log variance, the mixture and the linear logit. The derivative of u j transpose context is the context vector. These formulas apply away from final clipping. The actual implementation also handles clipping derivatives, batch averaging, regularization and gradient clipping.

### 19:35 — Training details that affect the comparison

Worked illustration • not new market evidence

$$
\text{earlier fit}\to\text{later base forecast}\to\text{mature residual target}
$$

Residual experts must not train against an unrealistically accurate in-sample base. Chronological out-of-fold prediction fits the shared base before a fold and predicts that later fold. Residual training then uses only mature labels. This preserves the direction of information flow through the entire predictor.

$$
300\text{ Adam steps};\quad\text{three retained seeds};\quad\text{monthly refits}
$$

The original model study used three hundred full-batch Adam steps with the frozen settings and retained three initialization seeds. Their variance predictions are averaged, not selected for favorable outcomes. The final forecast-to-control study restores these predictions without fitting again. Monthly refitting describes the historical market study. The synthetic generator study instead refits every sixty-four origins after its one-hundred-twenty-eight-origin warmup. Neither schedule is evidence that old capabilities survive continual learning. Dense training evaluates all experts; sparse top-one inference is a separate capability.


## 5. Construct the synthetic financial worlds

Source: moe_research/synthetic.py; MR synthetic protocol and results

### 20:52 — Known hidden regimes, noisy observable clues

Worked illustration • not new market evidence

$$
k_{t,a}=(\lfloor t/32\rfloor+a)\bmod3
$$

The synthetic benchmark is separate from the market data. It creates two artificial assets and five hundred twelve daily origins. In the basic family, the hidden regime changes in thirty-two-day blocks, with an asset offset. This schedule is known to the evaluator. The learner is not handed the true regime label.

$$
u,v\sim\mathcal N(0,0.7^2),\quad\xi=k-1+\varepsilon,\quad\varepsilon\sim\mathcal N(0,0.18^2)
$$

For each observation, sample two Gaussian variables with standard deviation zero point seven. Create a noisy visible clue around the regime index minus one. The clue is correlated with the hidden regime but does not identify it perfectly. This is a controlled way to ask whether observable context can help choose useful corrections.

### 21:46 — Build the features and latent variance

Worked illustration • not new market evidence

$$
x_1=-7+u,\quad x_2=-7+v,\quad x_0=x_1+1.1\xi
$$

The three synthetic feature values are built from those draws and the noisy clue. They are constructed feature inputs, not extracted hourly market prices. Their negative scale is appropriate for log-variance-like quantities. The study’s feature processing and router then use the permitted observable information.

$$
s=-6.7+0.35u+0.15v+0.08a,\quad d=b_k+m_kv
$$

The generator defines a shared log-variance component s and a regime-dependent correction d. The regime biases are negative zero point six, zero, and zero point six. The slopes are negative zero point nine, zero point eight, and negative zero point nine. Exponentiating s plus d produces the hidden positive variance.

$$
v^*=e^{s+d},\quad Y=v^*G,\quad G\sim\operatorname{Gamma}(12,1/12)
$$

The observed target is noisy: multiply hidden variance by a Gamma draw with shape twelve and scale one twelfth. A Gamma variable has mean shape times scale and variance shape times scale squared. Here its mean is one and variance one twelfth. Conditional on the features and hidden regime, the observed target has mean v star but is not identical to it.

### 23:06 — A complete synthetic numerical example

Worked illustration • not new market evidence

$$
u=0.2,\ v=-0.1,\ a=0,\ k=1,\ \varepsilon=0.05
$$

Choose illustrative values, not an archived experimental observation. Regime one and noise zero point zero five give visible clue zero point zero five. Then x one is negative six point eight, x two is negative seven point one, and x zero is negative six point seven four five.

$$
s=-6.645,\quad d=0+0.8(-0.1)=-0.08,\quad v^*=e^{-6.725}
$$

Substitute the same values into the shared log component. Negative six point seven plus zero point zero seven minus zero point zero one five gives negative six point six four five. The regime-one correction is negative zero point zero eight. Add them and exponentiate to obtain the hidden variance.

$$
G=1.1:\quad Y=1.1e^{-6.725}\approx0.001321
$$

If the illustrative Gamma realization is one point one, the target is one point one times the latent variance, approximately zero point zero zero one three two one. The training row contains observable features and the delayed target. The true regime and oracle variance are for evaluation, not privileged router inputs.

### 24:21 — Six families ask different questions

Worked illustration • not new market evidence

$$
\text{separable},\ \text{redundant},\ \text{stationary}
$$

The separable family creates corrections aligned with observable regime clues. The redundant family removes the correction entirely, testing whether experts are unnecessary. The stationary family replaces regime-dependent correction with zero point six times tanh of u, a smooth nonlinearity that does not require meaningful regime specialization.

$$
\text{rare},\ \text{misleading},\ \text{recurrence}
$$

The rare family makes the third regime infrequent. The misleading family removes context for an interval and later reverses the visible clue. The recurrence family blends neighboring corrections over time and reverses the correction during one interval. Eight generator seeds per family give forty-eight cases. These deliberate constructions test mechanisms; they are not evidence about actual cryptocurrency returns.

### 25:23 — What the synthetic controls showed

Saved synthetic means • lower normalized QLIKE is better

$$
\text{separable: soft }0.076793,\quad\text{direct }0.081287
$$

Soft routing learned the separable positive control in all eight seeds. Its mean normalized QLIKE there was about zero point zero seven six eight, compared with zero point zero eight one three for direct context. But a positive constructed case is only one test. The direct-context control won the rare-regime mean.

$$
\text{recurrence: soft }0.329126,\quad\text{direct }0.300263
$$

The recurrence family exposed harm under the expanding-refit procedure, and soft routing was worse than direct context on average. Top-one prediction was worse than soft routing in every family, despite executing fewer expert calls. All families remain in the evidence. We do not turn the favorable case into a universal specialization or retention claim.


## 6. From marginal variances to portfolio covariance

Source: Paper §4.1; common causal covariance estimator

### 26:19 — Why three variances are not enough

Worked illustration • not new market evidence

$$
\operatorname{Var}(b_1R_1+b_2R_2)=b_1^2v_1+b_2^2v_2+2b_1b_2\operatorname{Cov}(R_1,R_2)
$$

A portfolio combines returns. Squaring its centered weighted sum creates individual squared terms and cross terms. Those cross terms are covariances. Two individually risky assets can partially offset one another, or move together. Three variance forecasts alone do not specify the risk of a three-asset basket.

$$
h=b^\top\Sigma b
$$

A covariance matrix places variances on its diagonal and pairwise covariances off the diagonal. The quadratic form b transpose Sigma b expands into all weighted variance and covariance terms. Here b is a three-entry portfolio direction, Sigma is three by three, and h is one scalar predicted basket variance.

### 27:13 — Calculate the effect of correlation

Worked illustration • not new market evidence

$$
b=(1/2,1/2)^\top,\quad v_1=v_2=0.0004
$$

Use a two-asset illustration with equal weights and two percent volatility per asset. At zero correlation, covariance is zero. Each diagonal contribution is one quarter times zero point zero zero zero four, so the total variance is zero point zero zero zero two.

$$
\rho=0:\ h=0.0002;\quad\rho=0.5:\ h=0.0003
$$

At correlation one half, covariance becomes one half times zero point zero two times zero point zero two, which is zero point zero zero zero two. The cross term adds zero point zero zero zero one to the basket variance. Portfolio volatility rises from about one point four one four percent to one point seven three two percent. This is why dependence matters.

### 28:06 — Build one common correlation estimate

Worked illustration • not new market evidence

$$
Q_d=\sum_{j=1}^{24}r_{d,j}r_{d,j}^\top
$$

For each valid day, an hourly return vector contains the synchronized returns of the three assets. Its outer product is three by three. Summing the twenty-four outer products creates a realized covariance proxy. The estimator averages the last sixty valid strictly mature daily matrices, requiring at least thirty. Future target days never enter the current estimate.

$$
R=0.8\widetilde R+0.2I,\quad D=\operatorname{diag}(\sqrt{v_1},\sqrt{v_2},\sqrt{v_3}),\quad\Sigma=DRD
$$

Normalize the averaged covariance into correlation, then shrink twenty percent toward the identity. Each candidate supplies its own standard deviations through the diagonal matrix D, while all candidates use the same R and eligibility. This separates marginal forecast differences from a changing correlation-estimation method.

### 29:04 — Why this produces nonnegative quadratic risk

Worked illustration • not new market evidence

$$
z^\top(rr^\top)z=(r^\top z)^2\ge0
$$

For any vector z, the quadratic form of an outer product is a square and cannot be negative. That makes each outer product positive semidefinite. Sums and averages preserve this property. Normalization by positive diagonal scales also preserves it; identity shrinkage adds a positive-definite contribution.

$$
z^\top DRDz=(Dz)^\top R(Dz)\ge0
$$

Substitute D z as a new vector in the correlation quadratic form. The modeled portfolio variance is therefore nonnegative. This is an algebraic coherence guarantee. It does not guarantee that predicted variance is calibrated to future outcomes, or that a strategy using it will make money.


## 7. Derive the constrained risk decision

Source: Paper §4.2; fixed-direction diagnostic, not dynamic optimal control

### 29:54 — Choose a direction, then choose its scale

Worked illustration • not new market evidence

$$
b=(1/3,1/3,1/3)^\top,\quad w=sb,\quad\tau=0.10/\sqrt{365}
$$

The diagnostic fixes an equal-weight direction across Bitcoin, Ether and Solana. The scalar s controls total exposure. The nominal annual standard-deviation target is ten percent; the study uses square-root-of-three-hundred-sixty-five scaling to define the daily target. This is the chosen convention, not a guarantee about dependent future returns.

$$
\sqrt{w^\top\Sigma w}=s\sqrt h\quad(s\ge0)
$$

Substitute w equals s b into portfolio variance. The scalar appears twice, giving s squared h. Taking the nonnegative square root yields s times square root h. To match daily risk tau without a cap, set this expression equal to tau and solve for s.

### 30:45 — Where does the cap of 0.75 come from?

Worked illustration • not new market evidence

$$
s\le1,\quad s|b_i|\le0.25\quad\Rightarrow\quad s\le0.75
$$

The gross-exposure limit is one, and each asset’s exposure limit is one quarter. With an equal-third direction, each asset receives s over three. Requiring s over three to be at most one quarter gives s at most three quarters. This per-asset restriction is tighter than the gross limit.

$$
s(h)=\min\!\left(0.75,\frac{\tau}{\sqrt h}\right)
$$

The feasible policy takes the smaller of the cap and the risk-target scale. As forecast variance grows, the inverse-square-root curve decreases. The flat part shows where the cap binds. This is an illustrative curve; the final historical forecast-scale caps did not bind in the tested sample.

### 31:33 — Derive the policy as a minimizer

Worked illustration • not new market evidence

$$
J(s;z)=\left(\frac{s\sqrt z}{\tau}-1\right)^2
$$

Define a normalized risk-target deviation. Here z is a nonnegative scalar variance argument, unrelated to the input vector in the other tutorial. The ratio compares predicted standard deviation at exposure s with the target. Subtracting one measures relative deviation; squaring penalizes either side.

$$
\frac{\partial J}{\partial s}=\frac{2\sqrt z}{\tau}\left(\frac{s\sqrt z}{\tau}-1\right),\quad\frac{\partial^2J}{\partial s^2}=\frac{2z}{\tau^2}>0
$$

Differentiate the outer square, then multiply by the derivative of its inner linear expression. For positive z, the second derivative is positive, so the stationary point is the unique unconstrained minimum. Setting the first derivative to zero gives s equal to tau over square root z.

$$
s^*(z)=\min(0.75,\tau/\sqrt z)
$$

If that point lies beyond the cap, the objective is decreasing over the entire feasible interval, so the upper endpoint minimizes it. If z is zero, the objective is one for every feasible s; the evaluator chooses the cap as a convention. Forecasts themselves are required to be positive.

### 32:45 — Compute an exposure by hand

Worked illustration • not new market evidence

$$
\tau\approx0.00523424,\quad h=0.0004:\ s\approx0.261712
$$

Ten percent divided by square root of three hundred sixty-five is about zero point zero zero five two three four two four. If basket forecast variance is zero point zero zero zero four, predicted basket standard deviation is two percent. Dividing the target by two percent gives total exposure about twenty-six point one seven percent.

$$
w_i=s/3\approx0.087237\quad(h=0.0004)
$$

Each equal-weight asset receives one third of the total exposure. Divide zero point two six one seven one two by three to obtain about zero point zero eight seven two three seven, or eight point seven two percent. The diagram still uses the original basket variance, zero point zero zero zero four.

$$
h^\prime=4h=0.0016,\quad s^\prime=\frac{s}{2}\approx0.130856
$$

Now quadruple the predicted variance. Standard deviation doubles, so the uncapped total exposure halves. The point moves to variance zero point zero zero one six and exposure zero point one three zero eight five six. This is a mathematical illustration, not an empirical account outcome. We can now evaluate a forecast-induced action against the later realized proxy.

### 34:08 — An evaluator can use hindsight; the policy cannot

Worked illustration • not new market evidence

$$
\mathcal R(h,y)=J(s(h);y)-J(s(y);y)\ge0
$$

At decision time the policy knows forecast h and uses s of h. After the day ends, the evaluator observes realized proxy y. It compares the incurred objective with the minimum objective achievable at the same bounds if y had been known. Subtracting that minimum gives nonnegative excess loss.

$$
\text{current action}:s(h);\qquad\text{later reference}:s(y)
$$

The hindsight reference is not a deployable oracle and is never used to place the current order. This is excess realized-proxy risk-target loss, not missed trading profit or a dynamic value function. Cash receives objective one because zero exposure misses a positive risk target. The chosen evaluation objective determines what counts as good.

### 35:02 — Forecast loss and decision loss are different

Worked illustration • not new market evidence

$$
\mathcal R=(\sqrt{y/h}-1)^2,\quad Q=y/h-\log(y/h)-1
$$

When neither the forecast nor hindsight scale is capped, the hindsight target deviation is zero. Substituting the forecast scale into the realized objective gives square root of y over h, minus one, squared. Normalized QLIKE uses a different function of the same variance ratio.

$$
y/h=4:\quad\mathcal R=1,\quad Q=3-\log4\approx1.614
$$

If the realized proxy is four times the forecast, its square-root ratio is two. Decision loss is therefore one. QLIKE is four minus log four minus one, about one point six one four. Neither value is a return or a currency amount. They summarize different errors.

$$
Q-\mathcal R=2(u-1-\log u)\ge0,\quad u=\sqrt{y/h}
$$

Substitute u squared for y over h and expand the square. The difference becomes twice u minus one minus log u, which is nonnegative because log u is at most u minus one. This pointwise inequality between two losses does not make their rankings across models identical. Caps can also make different forecasts yield the same action.

### 36:17 — The subtle expectation distinction

Worked illustration • not new market evidence

$$
\mathbb E[J(s;Y)]=\frac{s^2\mathbb E[Y]}{\tau^2}-\frac{2s\mathbb E[\sqrt Y]}\tau+1
$$

There is a further limitation worth deriving. Expand the square before taking expectation. For a fixed exposure s and a random future proxy Y, linearity moves the constants outside. The result contains both the mean of Y and the mean of square root Y. These are different statistical objects.

$$
\frac{d}{ds}\mathbb E[J(s;Y)]=\frac{2s\mathbb E[Y]}{\tau^2}-\frac{2\mathbb E[\sqrt Y]}\tau
$$

While differentiating with respect to s, the distribution of Y is held fixed. The derivative of s squared is two s, and the derivative of the linear term removes s. The expectation of Y and the expectation of square root Y are constants in this derivative.

$$
0=\frac{2s\mathbb E[Y]}{\tau^2}-\frac{2\mathbb E[\sqrt Y]}\tau\quad\Rightarrow\quad s\mathbb E[Y]=\tau\mathbb E[\sqrt Y]
$$

Set the derivative to zero. Move the second term to the other side, multiply both sides by tau squared, and divide by two. The second derivative is two times mean Y divided by tau squared, which is positive when mean Y is positive. Thus the stationary point is the unique unconstrained minimum.

$$
s_{\rm expected}=\frac{\tau\mathbb E[\sqrt Y]}{\mathbb E[Y]}\ne\frac{\tau}{\sqrt{\mathbb E[Y]}}\ \text{in general}
$$

Differentiate this expected objective and set its derivative to zero. When mean Y is positive, the unconstrained optimum is tau times mean square root Y divided by mean Y. A mean variance forecast plugged into the earlier rule need not minimize this expected objective. The finite cap must also be applied. We are not claiming a universally optimal decision rule.

### 37:58 — A two-outcome expectation calculation

Worked illustration • not new market evidence

$$
P(Y=0.0001)=P(Y=0.0009)=1/2
$$

Consider an illustrative random variance proxy with two equally likely outcomes. Its square root is zero point zero one in the first outcome and zero point zero three in the second. We compare taking the average before versus after taking the square root.

$$
\mathbb E[Y]=0.0005,\quad\mathbb E[\sqrt Y]=0.02,\quad\sqrt{\mathbb E[Y]}\approx0.022361
$$

Average the variances to obtain zero point zero zero zero five. Average the square roots to obtain zero point zero two. Taking the square root of the average variance instead gives about zero point zero two two three six one. The two operations do not commute.

$$
s_* =\tau(0.02)/0.0005\approx0.209370,\quad s_{\rm plug}=\tau/\sqrt{0.0005}\approx0.234082
$$

Using the same daily target as before, the expected-loss optimizer is about zero point two zero nine three seven. Plugging the mean variance into the forecast-scale rule instead gives about zero point two three four zero eight two. Both lie below the zero point seven five cap, so no clipping changes this comparison.

$$
\mathbb E[J(s_*;Y)]=0.200000<\mathbb E[J(s_{\rm plug};Y)]\approx0.211146
$$

Substitution into the expanded expected objective gives zero point two for the optimizer and about zero point two one one one four six for the plug-in scale. This is a two-outcome mathematical illustration, not new financial evidence. It explains why optimizing a forecast score and optimizing this decision loss are different questions.


## 8. From a diagnostic to a continuous account

Source: Paper §4.3; archived operational replay and accounting

### 39:33 — The operational direction can change

Worked illustration • not new market evidence

$$
a_i=1/\sqrt{v_i},\quad u_i=a_i/\sum_j a_j
$$

The separate operational replay does not keep equal relative weights. It starts with inverse-volatility scores. An asset with lower forecast volatility receives a larger score. Normalizing those scores gives a direction u whose entries sum to one. Changing a forecast can now alter both the direction and the total exposure.

$$
\bar w=\min\!\left(1,\frac\tau{\sqrt{u^\top\Sigma u}}\right)u
$$

The allocator scales that direction toward the risk target, clips individual components to one quarter, then rechecks forecast risk and scales down if required. That is different from the fixed-basket diagnostic. Its account returns, fees and funding cannot be substituted into the diagnostic’s log-return basket formula.

### 40:26 — A ledger is a state-transition model

Worked illustration • not new market evidence

$$
E=C+\sum_iq_i(M_i-\bar P_i)
$$

The account state includes cash, signed positions, entry prices and pending orders. Equity equals cash plus unrealized profit at current marks. A mark values a position; a fill price records a transaction. They need not be the same observation or arrive at the same time.

$$
\Delta\widetilde C=-\Delta qP-\mathrm{fee},\qquad E=\widetilde C+\sum_iq_iM_i
$$

An independent inventory cashbook records a fill by subtracting quantity change times fill price and the fee. Add marked inventory to recover equity. Both accounting representations should reconcile. Buying one unit at one hundred with a one-unit fee, then marking it at one hundred two, gains one unit of equity net of that fee, before funding.

### 41:17 — Funding, costs and chronology

Worked illustration • not new market evidence

$$
\Delta C_{\rm funding}=-q_{f^-}M_f\,r_f
$$

Funding uses the signed position immediately before its effective time, the funding mark and the rate. A positive-rate long position pays under this convention; a short position has the opposite sign. Event ordering matters. Using a position that only exists after the event would charge the wrong account state.

$$
\text{known mark}\to\text{admission}\to\text{later simulated fill}
$$

The replay uses dated rule evidence, rounding and minimums, later hourly trade opens with adverse slippage, native marks and funding. It assumes executable full quantity at that hourly open and has incomplete historical execution rules and depth. Accounts continue through the year without daily resets; residual inventory remains marked at the end. This is a research approximation, not a live execution result.


## 9. Read the historical evidence and its limits

Source: Paper §§5–7; frozen PC results, no new fitting

### 42:17 — One matched sample, several different questions

Worked illustration • not new market evidence

$$
3\text{ assets}\times364\text{ paired dates}=1092\text{ rows}
$$

The final study uses frozen Bitcoin, Ether and Solana perpetual forecasts from calendar twenty twenty-five. All three hundred sixty-five days remain in account chronology. The first day lacks the required mature covariance history, so every arm holds. This leaves three hundred sixty-four joint diagnostic dates and one thousand ninety-two marginal forecast rows.

$$
6\text{ models}\times2\text{ cost settings}=12\text{ risky accounts}
$$

The account replay compares six models at two declared cost levels, with one shared cash control. All begin at ten thousand USDT. Dates are reused development evidence, not a newly opened untouched confirmation sample. Existing predictions and fixed policies are restored; the final paper stage does not refit or search for a better result.

### 43:15 — Paired uncertainty must respect time dependence

Saved primary comparison • 14-day calendar-block interval

$$
d_t=\mathcal R_{\rm soft,t}-\mathcal R_{\rm direct,t},\quad\bar d=\frac1T\sum_t d_t
$$

Subtract the direct-context loss from the soft-router loss on each matched date. Negative differences favor soft routing. Comparing the same dates reduces confounding from which market days are included. Nearby days can remain dependent, so treating all dates as independent draws would give a misleading precision calculation.

$$
\bar d=-0.000668,\quad95\%\text{ interval }[-0.003251,0.001852]
$$

The frozen analysis resamples fourteen-day calendar blocks, with two thousand bootstrap draws and seven- and twenty-eight-day sensitivities. The reported interval spans zero. It does not establish superiority, and it does not establish equivalence. No favorable window or new practical threshold was selected after seeing these results.

### 44:09 — The best marginal score was not the best decision score

Saved fixed-basket mean excess losses • lower is better

$$
\text{marginal QLIKE: soft }0.340595<\text{pooled }0.343667
$$

Soft routing has the lowest marginal forecast point loss among the six final models on the matched sample. That is a descriptive ranking. Pooled HAR, however, has the lowest basket QLIKE and the lowest mean excess risk-target loss. Aggregation and the decision objective change what counts as a better forecast.

$$
\text{excess loss: pooled }0.148005<\text{soft }0.157253
$$

The forecast-scale cap never binds in these historical diagnostics, so cap saturation is not the explanation for the observed result. The paper offers plausible alternatives but does not causally isolate them. A result that a mathematical fixture can produce is not automatically the cause of an empirical pattern.

### 45:01 — All twelve risky account paths lost money

Saved base-cost final equity (USDT) • axis starts at zero

$$
\text{start}=10000;\quad\text{soft}=9803.37;\quad\text{direct}=9820.33
$$

At base costs, the soft-router account ends at nine thousand eight hundred three point three seven USDT. Direct context ends at nine thousand eight hundred twenty point three three, and pooled HAR at nine thousand eight hundred eighty-four point three four. Cash stays at ten thousand. These are saved historical simulation outcomes.

$$
\text{pooled}=9884.34;\qquad\text{cash}=10000
$$

Every risky model loses money under both cost settings. A risk forecast is not an expected-return model, and the fixed long-only policy supplies no proven directional edge. Lower forecast loss, lower realized risk and better account profit are different claims. Cost stress also changes later account-dependent orders, not just a final cash deduction.

### 45:57 — What the completed study establishes

Worked illustration • not new market evidence

$$
\text{working implementation}\ +\ \text{bounded empirical assessment}
$$

The project implements a shared forecast, independent trainable residual experts, a learned gate, sparse top-one prediction and a path into independently reconciled account bookkeeping. Constructed synthetic worlds show some useful specialization. Those are real capabilities and findings, even though the primary financial routing increment remains inconclusive.

$$
\text{no demonstrated routing superiority or deployment readiness}
$$

The controlled state is the account, while market observations are exogenous inputs; this is not an action-conditioned market world model. Periodic refits do not establish continual retention, and this one-step risk policy is not a multi-period optimal controller. The tutorial’s purpose is to let you understand, calculate and critique the completed study. The transcript links the paper, source evidence, limitations and reproduction instructions.

## Sources and further reading

- [Completed paper](https://github.com/HowardLiYH/financial-risk-control/blob/547babd49844de7a1ae07b46e95be3bdee730ab7/docs/v2/paper_completion/paper.pdf) — Main financial study and final claims.
- [Paper source](https://github.com/HowardLiYH/financial-risk-control/blob/547babd49844de7a1ae07b46e95be3bdee730ab7/docs/v2/paper_completion/paper.tex) — Exact equations, accounting conventions and saved tables.
- [Synthetic generator](https://github.com/HowardLiYH/financial-risk-control/blob/547babd49844de7a1ae07b46e95be3bdee730ab7/trading_agents/v2/moe_research/synthetic.py) — Exact six-family construction; no market observations are synthesized in this tutorial.
- [Synthetic results](https://github.com/HowardLiYH/financial-risk-control/blob/547babd49844de7a1ae07b46e95be3bdee730ab7/docs/v2/MR_SYNTHETIC_RESULTS.md) — All six families, including unfavorable results.
- [Final control results](https://github.com/HowardLiYH/financial-risk-control/blob/547babd49844de7a1ae07b46e95be3bdee730ab7/docs/v2/paper_completion/PC_CONTROL_RESULTS.md) — Fixed-basket and continuous-account outcomes.
- [Claim–evidence map](https://github.com/HowardLiYH/financial-risk-control/blob/547babd49844de7a1ae07b46e95be3bdee730ab7/docs/v2/paper_completion/CLAIM_EVIDENCE.md) — Source artifacts supporting the manuscript claims.
- [Build and reproduce](https://github.com/HowardLiYH/financial-risk-control/blob/547babd49844de7a1ae07b46e95be3bdee730ab7/docs/v2/paper_completion/BUILD_AND_REPRODUCE.md) — Research reproduction instructions; distinct from tutorial rendering.
- [Literature review and access limitations](https://github.com/HowardLiYH/financial-risk-control/blob/547babd49844de7a1ae07b46e95be3bdee730ab7/docs/v2/paper_completion/LITERATURE_REVIEW.md) — Includes closer residual-mixture work and explicitly records inspection/access limits.
- [Full bibliography](https://github.com/HowardLiYH/financial-risk-control/blob/547babd49844de7a1ae07b46e95be3bdee730ab7/docs/v2/paper_completion/references.bib) — All related references in the completed paper.
- [Corsi (2009), HAR](https://doi.org/10.1093/jjfinec/nbp001) — Heterogeneous autoregressive volatility precedent; this project uses its specified adapted features.
- [Jacobs et al. (1991), Adaptive Mixtures of Local Experts](https://www.cs.toronto.edu/~fritz/absps/jjnh91.pdf) — Input-dependent expert combinations.
- [Jordan and Jacobs (1994), Hierarchical MoE](https://doi.org/10.1162/neco.1994.6.2.181) — Classical gating architecture.
- [Shazeer et al. (2017), Sparsely-Gated MoE](https://arxiv.org/abs/1701.06538v1) — Conditional-computation precedent.
- [Dai et al. (2024), DeepSeekMoE](https://aclanthology.org/2024.acl-long.70/) — Shared and specialized contributions; architectural inspiration only.
- [Patton (2011), Volatility forecast comparison](https://public.econ.duke.edu/~ap172/Patton_vol_proxies_JoE_2011.pdf) — Forecast evaluation with imperfect volatility proxies.
- [Moreira and Muir (2017), Volatility-Managed Portfolios](https://www.nber.org/papers/w22208) — Volatility management precedent, not a profitability guarantee.
- [Elmachtoub and Grigas (2022), Smart Predict, then Optimize](https://arxiv.org/abs/1710.08005v5) — Decision-focused context; this project is forecast-trained and decision-evaluated.
- [Boyd et al. (2017), Multi-Period Trading via Convex Optimization](https://web.stanford.edu/~boyd/papers/cvx_portfolio.html) — Contrast with a genuine multi-period decision framework.
