
﻿﻿# Methodology

The Blue Swan classification and rating methodology is based on a combination of a multi-faceted weighted average for each of the four sections ([Market][1], [Development][2], [Sentiment][3], and [Community][4]) and a quintile classification for time series and most data sets.

Our goal is to maintain an objective and unbiased market opinion and classification for this new asset class. We recognize that there is no prevailing method in use and all information found on rating sites can be highly subjective to commercial interests and paid advertisement for projects. While these efforts are all interesting, from an investor perspective, the lack of aggregated professional information is hindering the growth and potential for the market.

We enriched market data sets seeking ways to go beyond financial market data, in an attempt to cover facts about the project development transparency, the teams behind the project, incorporation of business and regulatory uncertainty and how the community is engaged with the project and the media is responding to the specific steps the project is taking as it evolves.

Our grading goes from A–E for the great majority of cryptoassets; those projects that have no trading currency (i.e. during the pre-ICO phase) are classified as F. Projects with no white paper or lacking development also get an F grade. The classification takes time series into account and metrics may expose different distributions (normal, logarithmic) depending on the data set.

The service collects all data on a daily basis, and market data is acquired within a 24-hour period via websocket streaming or REST APIs, depending on the exchange.

The service monitors tens of data sources and tracks official regulatory channels. Our commitment to quality and coverage is demonstrated in the continuous expansion of our coverage in all relevant jurisdictions.

The scores are computed daily for all sets. This ensures that our offering is responsive to quick market swings. While it is typical to find assets moving on a daily basis, we believe that the weekly trend is the most relevant to track.

## Classification

Classification scores depend on the data distribution. For normal distributions, the classes are calculated in quintiles as follows:

- **Grade A:** Q1 Top 20 _(above 80%)_
- **Grade B:** Q2 (60–80%)
- **Grade C:** Q3 (40–60%)
- **Grade D:** Q4 (20–40%)
- **Grade E:** Q5 _(below 20%)_

The score distribution follows a logarithmic distribution, with very few assets ranking in the top 20 quintile (A).

[1]: market.md
[2]: development.md
[3]: sentiment.md
[4]: community.md
[5]: regulatory.md

## User Guide for Home Page
### Weekly Insights
On the home page, blue swan grading shows weekly highlights as the first section and weekly grading as the crux of different components as shown in the image below.

![Weekly Insights](https://lh3.googleusercontent.com/ZsFJawPzcVPdCZA1hh_2cGkPHN5YqyXoJaxQZW-sj0Aidd5nBvo5Igh6vxpNgF_6MbddKZYnJ_sMO8dC9cZhNek20Zj_uT_9xg1YwORCRA2Z9CS-dYyzDGh7u4s6KyrzezaTEXn7sDky8gnVFmTzW_yLBYoQdpeiPZkzhnfDVt_vQjNAyqs1QJw3XIPKmxQV4PBkZhurE8E20TtfVZqsCGlzET2NoforqDKyiQ6FXdXf6tSPoIkzF4JnL5tBzhJYSc0uOngCEBCNv90ehKBinDNBfRi0aDd_HerK6GzsqxhBWwceu3BmDQADV2J2anmga357xNquJY-fkdQN5PVug8LG7u3peOXfGhqZ5Y3jgvN10Qgw1uEgFbOxRpsRlajRpIWfYmu7VtRyLT1rcQYO8avETZyqgn2g4vp9RmpRnu1jjHENVL9FgsztKrye9ljNOOhz5dcxlselSVUERgz8jwNetArgRTixuSJJuFJtDMNI4_2Rg7MO4O6zeRinEfgeO_HErjTEZ0CrjmZ6awBQun7vSBswrkYxqUjR4v_eH4UzofyNESzE_SJCMWYpxQVbo1ezOMviHdHqCe2YrgfteWIaRRwShwE66ctOwnCItX6lATwqjAPYrsP__Jq7ubg=w1518-h723-no)

1. On the top bar of the home screen, the user has three quick access buttons to use different blueswan services such as Grading, API and Methodology.

![1](https://lh3.googleusercontent.com/tNi5TUjOHMlvW9Mh35zCv1AIOT7RbRx1-k7ffMjZ5LXBnQuoqDiGYjZzNLSyvzEIArv1KdZsjoVN5mDR9vqX3MHOYkDrBN7ZUtOHS6_ZftErvG6-uLpUmMdxiDGWD4GqifEqd9RYTUCTbEIhWJq3NFmH2monhqrxS68XS3wdKeak-cTeL7yOwq-ahSoDhSAXSbKvWZYXMiSwCdrYQlMUcfOreNehXEt32mEC-5i05ygRWKEwaHRFgUANgcibSYS2bSuy6FgSUjF0m-8O0GBC_Sc0FFrezNB3pxqQxiLdMGAiqNeT55LqfS1c9uui2wOZxET5iO93LiuDlCDG8VmzfWyWUaE8q6pgXIxIoX3c9ZJUoA9VyG-eI3H-0c4UuHt2yjOiMzqDNq_Chu_vufpvvCu9kRhhVn5tpKVAD5dU_ryD4GgRiWcWIuKTJUdwzxOcRqpReCRONtibQOdRwAw5-JDuUKxref8bpCeQpomr3z_JEcI_ih_VbxKmMGYeUQ_MIGHMdo6ZuUZKpQkmujzEmhHgPpFh783p7WPStOFBf91xO5DIunvjzyV_smG_KbI0nihr-3EVl7iRV6ycitjEt4IVLJs6DHBtDzzGTvkoI5mAo-_rEjFCjt5gOMdruwQ=w884-h261-no)

2. **Grading:** Grading button is by default view after login.


3. **API:** By clicking on the API button, a user can read API references in a new tab. API references are the detailed syntax of our APIs provided with example code.

![3](https://lh3.googleusercontent.com/7wFcPwb7uEtgIBhWtrSaEsV4xp9MHdZzQ5-I7jcsRsAHlPDoh9XAbNmKDPxaFAySCqvv4yQEEcmFovU6ZyZlltGCydtHSxlcdz8Vw5vW5xbps7zGBvo3ubCHuEuIUOu04KSOlLesy9Td8fqSxfZk2cldPBFDNKxseNH6L_fOZ_oCt3IYycG-lzbkKid33iR2Sf9v0eTY59xwWP1CNCTQln3dRlKyENT5fSTwchczAqeo4eS2K-3zbkMvvKwAjn6x-WBz3h6Qd539MVK9UMkbxiCJZV8u61rhBwJT3oi9QJi6Zdo4KoWKvhu42k06qwhp32I85oJWGln0Dbyck61zUF-ts9V6NRzyIPKdqxtphIQWPK1FLt2xQrYltcAcdFYDD8hkKIghzN0lLlN_W1eduolJurutiFAskMOt33XdoZpNP7jqWzzd8YklVxqhzJibqlO3fKLKy3UEazv3oIFXOvFhA_RKwhcZy9sNxMLDWrWJEs5O2ICng8Lvj2OvID8e5jvXRadfv53808C4_y6YsYVRmO6pj-xDFvZkd2AjB-9DmQY2P6Rt6omItHgT0e-DfqqCdXoaqQSU15fRzvFx5MNN5-XKjjmf4gWYicomq-DudiiqJBIjVYuaYAs9864=w884-h261-no)

![3.1](https://lh3.googleusercontent.com/9Qi-pmqdx1k3Ur0eu4922xPb4GYkgRJOH2uoL1hLJdYZf33382otKqVMtM2Vlflki-OsBGeYclBwyd0P7kM1-TIOfkZyU6D1cTCsKST_yLwMtgjRCReFLUVFW5b_zRncSivPwn3cZ7izHsQPZmcfBRbbrzYov-5tPkvZ0InHa4I_xgkFs3jW9EI7t-ZVCf1G8xSE8OC9ExJvXdS7tIB2_NdIjHjXyhFJAhc50SuURbcqweO6rtMdEGzYEVHuzq5bgW74zJP802VKEA9idbTgShYyk02ShSRsYh-KYxA66Ltl_6H4pkNBhHrHlYR2rUtHozKXet2--ELrc28ea-VpGFtpCQK3rxkYaxvHvdQNUcTDPF_ljlTrvOLOMGyD03y7kEgaLoxAiYG7nJuVrWOWhIf9E6A3ULTwF6qPZp0LbdwK3c_bymc9UNVEN8TlWEyZhDm4ZW1E9zpUUaqgNU0wXmGZehaNYcebNRjCUHI1zit-aMfduHkkNhAw1kO38Oaie-WGNob4ihSlUxdhWKj4szCcpatp5i0ZZYRaaxDFnhlGaUshDL44Vnzv4ZPKVMXd2xzxMEioFJZ9-u5vTGbYJlv-BHflNoka8hLX1vCpy3IQSrOoQwisPSisgxNnJDE=w1518-h723-no)

4. **Methodology:** Methodology button redirects the user to blueswan grading methodology in detail. The transparent methodology of blueswan gives insights on how our deep algorithms calculate grades and classify assets on various aspects.

![4](https://lh3.googleusercontent.com/riCFeoPEPXYX3uw8dcxq7X5BPv4QpPbcFO0-O-EDecm3UxGLNJFP6mN6WeuGQlq1FmJJmaXiCW66nDGS6A4xpWUUF5LppsyP-40N-vUY73ZDjzIhDEyzLNZfcepO04uJzusEwO7bFqbRYn8JGVOo46W1oHfIkAAu4U_q5wdLUWRssEmx_x3kC3GTkP7_ypcQUAVom8tHkV0VaZJ72KW9S6k7ayppZzJ4KkmsJV3V_mqwTyyJU3Zgo_cc0n_qa0Qz63_foVve_NlJWYITvX747TrQjnh2GR8H88ei-coPjK6O4c6RKRRnblW1Notd9TYIu08qidVzdTyH3V1JEDDgCEtXVl4sw_P_LiD_alaXLv3uqMfkst2Et-qIhwQo-zmPIU0USM-hIwM7S2MpDs29GRGaeg2JdTX36t_w0QM0U_xqxEyIkj-GkMEserIkNtlIJXGiX0yOVic1WAD2s_huCPS10_t3HhG8JUwU-P7momVjSIVJ-PjqTlVe9MmcIcYj6PtmLgX2QTJm2jIcGl8PwAZgi2XH1bwrWqrtmWZJZ3Cq5uBCDs4hjHWv6qGUZNmEUKDuvmKWX4sy10cb9c4Iz25KWQynU-iaZJ5DAq3ZoJtsDl5lEHavQbn0IMT7OQk=w1156-h657-no)

5. **Weekly Highlights:** weekly highlights give major insights into an overall market situation of all assets based on recent week’s data analysis.
6. **Grade Allocation:** The number of assets allocated in each quintile based on recent data is shown here. Clicking on particular grade class will show a detailed weekly grading of respective class assets in weekly grading section.
7. **Top Gainers:** This section shows only gainers in particular quintile in descending order. Clicking on any grade will show the top 5 gainers in that grade.
8. **Market Dominance:** A doughnut chart on the top right corner shows the top five market dominant assets in terms of market capitalisation. The coins and their market percentage is calculated daily based on market data.

### Weekly Grading: 
Weekly grading shows an overview of the latest status of assets in different factors such as Market, Development, Sentiment, Community.

1. **Search:** On the right corner in Weekly Grading section, a user can easily search any particular asset.
2. **Sorting grade segments:** From the drop-down menu just beside search bar, a user can easily select asset grade. After seleting asset grade, the weekly grading will be shown only for selected asset group.
3. **Sort by Grade:** By clicking on the first column Grade, a user can sort all shown assets in Ascending or descending order. If user has already filtered one grade group from the top right corner. The sorting will be according to the next column. Clicking on the grade of the asset (blue square), a user can jump to asset’s overview page for more detailed analysis.
4. **Sort by 7 Days:** Clicking on the second column ‘7 days’, user can sort all the current assets according to the gain/loss in past 7 days. Clicking on the numeric figure of the asset (7 days delta), a user can jump to asset’s overview page for more detailed analysis.
5. **Sort by Name:** Clicking on the third column ‘NAME’, a user can sort all assets according to their ticker initials in ascending/descending order. Clicking on the name of the asset (e.g. BTC), a user can jump to asset’s overview page for more detailed analysis.
6. **Price and Market cap:** The fourth and fifth columns show the current weighted average market price (USD) and total market cap (USD) respectively.
7. **Power FIltering:** The four major components of grading are shown in columns 6 to 9 (Market, Development, Sentiment, Community). The user can classify assets based on particular components using power filtering.
As shown above, the user can turn off one factor (e.g. Market) and will get asset grading based on remaining factors. The effect can be seen in column 2 (7 DAYS).
In case of all the factors are turned off, assets will be shown as usual with rating value 0.00 in the second column (e.g. 7 days).



