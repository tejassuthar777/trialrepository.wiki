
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

5. **Weekly Highlights:** weekly highlights give major insights into an overall market situation of all assets based on recent week’s data analysis. It contains three major features such as Grade allocation, Top Gainers, Market Domiance.

6. **Grade Allocation:** The number of assets allocated in each quintile based on recent data is shown here. Clicking on particular grade class will show a detailed weekly grading of respective class assets in weekly grading section.

![6](https://lh3.googleusercontent.com/bZlvgtyr8MarxCftjWjtbQtVp8663SjQjynat19JQKVobX4pwAQRxgi85e1OOrdbuuApSTyxxX5RMPTNK2uIUsY6-5neF_t-b94b-J5LvbRO4R6vkBgXSNYvYpK4vUNSZgiul9DAQspiOARd8ZxVXFDn6ySeZS--JgmAwE1WWakbGMXB6JMs3L_jve0EOqt8sQ1Gqc-rj5E5uzy3g-m39bsCKybbZmn1ZWjthh7pWVSLAFyKNq6dX4TdDjlassSGGoG5Gj01sZ89K3i0HLvTrr64Gp54mR4PiezUVmGKX4Yd63oZfcG8Y6yi94POyEFOo7YF6W9H5pNDRpZi_ysxf1X0kHeekPZdaoJUS5rcfkD5jfc_CzGPdoIvGVUSFRD2UrYbp7cKJIPU-bDbrHUQRt9kc7VguYKazEHPt3V4Wb_hddHQNIa3MagXZu0JCp0wgPjXdu_RGubquWHzGr8BZRphf8F0GkDwNqynRfAcS6BLrHby0f9Rv4Aoq2eci1_B3ihxchFKevlWH5d24bbi8VXwMrklCDgzwzH6CCwgE4J9RGMmYMi6hQO7kQk7Et_EV5jHdjz7x7zAKuTr5yjEMvt49wW2h8yfXL3MZ6XB9Tr-uxF-KnW9NG0sC_BUZu8=w1374-h312-no)

7. **Top Gainers:** This section shows only gainers in particular quintile in descending order. Clicking on any grade will show the top 5 gainers in that grade.

![7](https://lh3.googleusercontent.com/AG20ak9-n4MZGaonHntm6-SgEEsI9oGKIs1V3kCuzsUhNGe7cjXEyGwB2m4-Wrzlxyz4m8rxplcnhfCH_5s9QiwZf65a02S1NRtihzcasqmL4s-gjBsnJir781heM6I6YV1DYs9mR_CL9xmPfb82tHLMpU2GKKp1CgzQv3a3hkbuIV_iE_bJgi9viD45-wjj6xrIv2OUjoQa2pR5DcEHsXD-6uQEuJ1bQoC_mMnmWAxcNCHwM_QjolPsg-dboVQHutmX2wqglAiSUUC8uvoJrOjkDrb5wSy2cGFfCQnYTnyGSILQR2oan9CrayRHKgexm7WyShVEXEhQcxq2i5EpVJ58uaO54cy0ZXNc3QAINvSG7q1DrL0Ferq39NyWV3d3Jqd-Jyl9Uh4iGCwAI6QGrTYAv1gBuY99ggPMu-WBI7attIyS120j2Cq8VntTCamwx5DFP0-8OIRAjsACajnW3Rc9nYuOrm4VtB_q0HXD5b-y5rj-bnIq5uKlzEFrdPWPGX817Etfu6WTYDdnzlB4h7zXssjM3ykywnBfcq1BkRIkjULvkNLjiLmuPHnbwTRBiP4rIAijtsIWYBuXxa2alQBZoPETY22NdbF668lGe17GqPwL37jrSJ4XZkNorjI=w1374-h312-no)

8. **Market Dominance:** A doughnut chart on the top right corner shows the top five market dominant assets in terms of market capitalisation. The coins and their market percentage is calculated daily based on market data.

![8](https://lh3.googleusercontent.com/Re-67HXfHtQ5ucgwxryZUBaww2izP-s3zebBMDYKY5Yh6PQENOlMgJOdgMXc8pBzRshyeicB3RJAokFn7o_VCnRymWETW0J7bpf551PO2Jq9trVPv9QPLuLRm6Fh6z2dn3Al8UM-I1nGQqR0WV6rVQXg73yq-aabQwRQRH-9aWVnrJF6Pe-Gj_zTwWL-BTFXMSqr6pJ32IoPxl436xPb5B6ol1l5s0kELbFWRnHap3d16J82O2ckM1LlXeE_hDMko65J2yAGKgIWz7MnP5vJZ-BIyDKbUAhTKxezdow-TrbgEJPXzW2r1vt_q5qBxNiprZGP1ItdEAGShQczdpVUOfUZ8TZMTO1el_TA3s7G43o4Xv0zb6Xr4gG9vUCYLobl8mCjSF2OSoqAMFAYK6oxE86GM1sQk4ibiBqsO-vuR0Ovk7Nvmie-e4-gkFANFt8UXO74k_oAxaDd9yM6hbJ8a5HVKwcPUL8CxYcKNPr8AhcYEpiifxWxEJXDi7ThTZMrfao5UIG09Pv4YM4hCyn6j4I18Y--ytybWKzubLNbgyxg7H-O3_QRQGU3FkOmBaoGNzBtGiPBSzfGoSXa8m_s70X4t1CvpKg9WXqUuxePWHn5v5N0QoSOdvwu526PHaI=w1374-h312-no)

### Weekly Grading: 
Weekly grading shows an overview of the latest status of assets in different factors such as Market, Development, Sentiment, Community.

![weekly grading](https://lh3.googleusercontent.com/ihsAmRrL0yKaHHBdriVrFVX_4WKmeVUifnp8G6KwBwvxiJ6lkp3dI1e7Ine2Ud6hqcV5RP_Og0PbrDXC7dk7uvXikv56NbOsbdhAXB-T-7cTGyFG9qpRrH9dUgL3X8GJBEt8oUG9LGpdo3xgop5RyYFAeQvbnqaWDNuCM7XluWS-purRuY8_m1sxrSpV112JhD5k4LPv-9SyV8U6v2-66htpNHvC49LI1T4apaLwZqurdyTBUXgcZiREl7mbjNiM_GIx8qagBCrZKabVU9026huW6HZefRagSQiPQqgSPM9L3-_fYJH9BhRRFLuB922P3LsKkNkLikLzTsCwgmzQIKXu3FFLE-NsP6v-646IXZNK7Fvro5o6QLCCfi5bTYYYIO8RY1CQgbRr2K7Uefb2It45yuWqzerdw1Zvfx2ZlfeiQBQ8UPjr1w1cau4AIXIHUI-SGvnR8kzbkjgGXQiDg-r8r4z_mKNQRkapTALVUDEtZE-hFy7tHQDY1o-N9pPyWzRKN6VDuxZUUmKf0zIV1RtiiLA6JZqLemHTjQ9x3RAL_bMBfnWGtmjUbt_gNesUpQlo9g8NYzIijuUzjlx6tD4e0vPF6L5cAFPtVr_q5lNP82lU5GaE3jvwEY5A1V0=w1518-h674-no)

9. **Search:** On the right corner in Weekly Grading section, a user can easily search any particular asset.

![9](https://lh3.googleusercontent.com/eP01acUwC23Qfn-P31txxNRpq0aGdHdAROlvFcAvcGOGIxaH0ZlZDVJrle34vajzyniScje_PdQ_mcn3GoWSyztpjOIWGMQJGLzMIf_Ki3hk5ICU2oXJpdBQldvTcYLDvQR0jVij4KdSj80DFOkTMAthMuWnvfcv307Ych_5nQOptOW4mBUF9l9wKVw7RFttxpkn9LbfvM9rHtJL79o3NXCwcQ40KEsZsLf8e8RKtRXZYvIo2wg3nU3yuD5pfo9__0TCNQ5Dw2avNpuzUNWD2STtwjVp_f3PElEG5duI1H2htaQE77aL8FIULRV4BJLYc9kfCHBkyspJHA8NF3q2a5G-tcNAj9JVuJR4GMNEW-5wUANp9qXbs719wH2YLsTE2ebtYatV7dIlhEzAHg7phFpQA7xSvLDSNtORDrvoVO0G8WhCFAJTlY-1yeiVnumSgeJHv2L0SfDjyP6oUu2z7AfcvyFHZQMlqvEpF76OOpYLkVAecb5yfbIA63DBu3tUqnrGO9CjODCPXchDX33eXlgxe4qHUxeIipGnCEAEjDljSQghBvKIBC3b_sMPGwJ1KeXw8BmDZ4_HqeHm0Y7cFamiNs0mOkgauj1IGmPZo1GFIPH17egDmmmO8rpKRWE=w579-h177-no)

10. **Power Sort:** From the drop-down menu just beside search bar, a user can easily select asset grade. After seleting asset grade, the weekly grading will be shown only for selected asset group.

![10](https://lh3.googleusercontent.com/NnukCm-ThEgPXelrXfmk3mtFk_eQ3KiiL2s3v6pfkEbSJMHJ0SODdNxeATP6oz92sX6_upND3nyrKIdwryeT4ufB5q-dw8nAOI9RKERbd1P_OKw5Hqyw2b_qjY_DC-plNVKDxd0RSgQRsVkevN5e49b3obsyxMnaMbdYJexduFjumeQr_VEO4XYsBKHL3_xLaT7tuuzJ5gAFCrX5UQBmvNIaD5npCY9XWgXe26WaogH_SY2mGr3S_uqwQy9Qy5bYzNB78R9HdTJlz0boZgyM9_kukped1YOOAPncnVgGGHYhdY02GloLrhQtyhgbLxvq0-9siVPY_JMfMUTH_XG4DJep2gRAhuozmcX69q-BtRqNpJ59LBzhE75Czt5BDMoxtPVCKDdgIxW9k6vfjdX7ddm__DbIADJnHZURfUN6jn2DF6SPIbbanOGsH6Id_TJPMcVNMYkIR-RbFiPLo2FJNfVpNY-gnvpGUdtIPI1m_wGehhjn8PfUVS59ihCMnj6_pVBOqN0ibcGID0LvF8mLFwu8qD0is8vbDclROgCJItPMtV5Kpq7MnBKRSa8BqdC51nhZmrbX-puVVtadA4BzKh-0QtDtLA4EhjJumXIU0B2_ANNbebgPgmeSWola1Sw=w544-h293-no)

11. **Sort by Grade:** By clicking on the first column Grade, a user can sort all shown assets in Ascending or descending order. If user has already filtered one grade group from the top right corner. The sorting will be according to the next column. Clicking on the grade of the asset (blue square), a user can jump to asset’s overview page for more detailed analysis.

![11](https://lh3.googleusercontent.com/zcJEkbQE3MOh7fdosheTmcFFZ1cId4fNuTBYBvuXtHakIgQLlc37IixhO4Fv8kE0TPjIqVLJqEFokHUpPeka6xcHlxGBbFCH8brm2KctdiPSE_e9g11T33Wx8RVkbvf7BaSILY_7oci33WIywWptlSJl8OlBz1W7hJxMc8vZjMzZyta438GrFZiy9aGjqOV2hRg8cF4f4oxYB6-NISoXknxfOUTV8OenHLgThXW37NxKf-Qs1xFJP5-x8VDi15WwxS72WVPb6HaJYjWEh1GLqZYONP2fFSDb8jAKXVtKt3hfXfFFBd0I4fXlUSiFBuJc6zOcIUzW9Q1rhDkpC7ID3WuROYiIn6wWexi5800QNFhZUBrVMZcQgFgEqU_MI7TcEOpfJLRS7p8cEHOpJDb3wVjTOsddJeubZ9PyKMtL754rZ75ZFcsS2BveKCfzWdaebuaU4ZiBD_CaEbQ_yoLhmbDgcUxfhAAm47YHxWl2VAagmOJggHQy9pbjdgWid_0Zr5ZR6cB4fgK8YOLuiXjbXwt4l1oEnFZZWzK4emhVzTQkqvHG6U7ULxjqHOzlVSt6qPk4MBgPe1IOiaGuzMuHZ55ryVCVJkpelYT_YGt3H5d8J3SfljIkw85nQhfZmVA=w624-h382-no)

12. **Sort by 7 Days:** Clicking on the second column ‘7 days’, user can sort all the current assets according to the gain/loss in past 7 days. Clicking on the numeric figure of the asset (7 days delta), a user can jump to asset’s overview page for more detailed analysis.

![12](https://lh3.googleusercontent.com/l5AlAhFHbN1ihH64Z6DXBafGfYRGsSXwxuY3FV3aK7u6l1NmaFDQ_ghfs5F24evF6UW6spQF49Z-ENzj44JpLqE2iYLqL71LLxyfZbF6F0PstpyqM2QKFqYv9iEpqjy6Y_tDjCOBe51kcQ1xf4pT1VffszpBpXPwir1-LINSam6ygLi7GFFvnwx9Tc_asPSLa4ei6to3ByfEIGISxja07KY6O7yU3zs-t2GuvPhARRRVohceVbKzg3om6zJddmw5ul9iNwrpdAysx8VvhcFYrA4oKdmvdJyCYP-e0gkL6Qby4ovLjbmDIONM1snM24H01fFSg5uQm7KX7FIDk536sq4OYkQOVF1BKLNew3Lo-s1GoLJ-Q8d_UckjlUgvPU0vC_fMQLR7ABaDHyX2GXUqOynxl3KGtintGSAEguWlshr2fcrpM0Pq7xywivovM8uDkNuPXR8eEPtiyrQuNbtgTNBk8LoC_lwUcQ1uhqD88ujOhN4Gk7qBBNZlL7hopNBCZ1_NR2aCpO_HmgePEiUxHKJGP3thp88hMeIzvEqbrY0Tn3g5l4cP-ZvIluiDzL65k5YNtt4lEB6v1PPMVfZwl5PMm4YrWazaDDxaUr2b5IjGaUwpPx0qeZM0qmr1Iw0=w468-h334-no)

13. **Sort by Name:** Clicking on the third column ‘NAME’, a user can sort all assets according to their ticker initials in ascending/descending order. Clicking on the name of the asset (e.g. BTC), a user can jump to asset’s overview page for more detailed analysis.

![13](https://lh3.googleusercontent.com/EF5Yz39qhudWMv5ZcKh1RsfOl415dkKa2iJ4cziqa5K8i3cMS36B-oDdBJcAXMt4PVAC8anQhW7nfETF_UrqHG6moQUuHJ-zInrkOrEtO7xxNeXh0ZLx8O7HWFosKMulUADzG2HvNSc_HTevUNQPUhRZjFA14wHoYm6PiOBChIes_fY_ueXyzE5L8QX_j0zOYlzi9tPAbBIS1X1eGMNI4ZJlHtRu61yjefrwW0aLjcgumCQB34fYxDgIyf2GXzYh8wnPaynSdA3CueCF89dkRdtykPstoMohLU7lblPRDi34f_kS_7NXjITveHiQQVGG2QffBOBCZJ-QOBL4PBZXiC19C3C0EpNBPEUbwKVFpWmav6_TMjEBERqQv3uKDAaXMjMJgU25-OPwvID9BDSnbO8FDFvlpH-Kmgebhh1sPlMiWc-IVYYVWa-iPRRdjnWW6Rg0_j8SH7uQb-xCXzI7JFcfI-BJAWFkSKNLmL-iqbFIe0V7jLcYIwGbuqry0rIvx8cC-a3mRCdvKRbqeZzdEjWKejZLJNvk2yxh6xzQiDZRkLYdZdza2yfdqYoXF4ri9LzOUznl5ELRlckrV5lHBnH9MlLcddGGaj324qOZmXpqjM33lKCeSUmedTWAke8=w534-h340-no)

14. **Price and Market cap:** The fourth and fifth columns show the current weighted average market price (USD) and total market cap (USD) respectively.

![14](https://lh3.googleusercontent.com/cyapYtXH--NPJyxbfQQZKXkFCb-GTTBmdBnqcFemrKeOxsl49CvwxHUx6r7Boedr4eqww5pk3vS6qzwme2RWx2iF0Pm0dx2vJ2fMrVBg7gxLVxNSjYZvBGULJ-4T7fbFDR-CxIwML_vLCnkECS4aW_ou9TvOHRQscRCra75jywJl4SyQnbGDM9xPv-EnO6ES_knJ2R9kNYYyv5HF_IL7j7ZC1WjG2fZvepwYvzv3oH9nbOMBN8yLixcho-ZgAS2n8Le-5t8SHJ7w9aqQ6_oZiFm1_DK5dT7pAuIEMpq_75cwJC51lWSEzMfaylEE4w3tjc0kPGnhNCUSd7E-QiDmki1-nFpzZKfvJMSLpjIYluf67gPfBr7T3YoE7_IglApH-3nqemDe-6A2I-_yCTaC8kgoEGAPug6mnfq2rKHvSzghD3xamMCbTKZS-pb0LZD5pNmbczijy6-Co8gPeF5-j3On_31T4mY2zS0-9tZg8hmIPEyFXq8ln1VDA8TRHvkODV7xCIdNBcTzNWyC5OomBgN1DLuDGFseb7OLvBKHuK0Ita1Dj6URisjQpsGgSBgk30ul6zyi07wdmUGyU1P3qLsbtvQESl09QZCJZ8hTYs055B5-RDkIDXQnk3DF32Q=w764-h293-no)

15. **Power FIltering:** The four major components of grading are shown in columns 6 to 9 (Market, Development, Sentiment, Community). The user can classify assets based on particular components using power filtering.

![15](https://lh3.googleusercontent.com/32GnN7wx2F9U8jD9NOQR34SkWSGNObHsmFsca__bZLMdsy8X2JrlS45ogURmStAXTVNWhCBNQvW0dj2Y5Vjgt47YMpl6Rt3HrGJlGZjP00v3bYz4lKctxISngKBa2EuBiMcZIMQaD_KSdL0DyiS6qj9qkruxPbp6XPhuFQSV4g69SmDg61FI-cnQdRBKYzyjLlE4FKisNtL-LxyVd7V-55QOOsEhOpl1sNuPux1qr0mnuN8SmXWDZXcMjgX-IQPlKg2vtl-ajzg-Zx_OIr7bK1fB9q1j1ALDkynLoqQr-gTXaroJcOm6yyXss82xHUKB5y_SUPL6aJBnP8Khz-CwxqmAaLtV8Nmf4Cm54gkVty7608Zxni-ev30Hs_XeQaO0sdBuRjK8Wqde5gm5MSgdM1hksY6e4e31qdol3l_omfCvsGi_5hmyFSzI1TA8XK9A9LADK-CANi3OjFE4pbW9SxOkdRFkNaeHchnkiNuWE1vT4fpYnywX9uDz-szhJBqagn0LSR-jGAinKuP6wssdiGE7uD3GgHKgOR7FRRLAtc9336fplI5Qs2Zt4nv2t5yYjIRkkUz2iYPlx9rzXd2VgUu7fqsqNesNPwb9Kgw2BjGWhM6yHXxffm6PmgFg0NU=w989-h393-no)

As shown above, the user can turn off one factor (e.g. Market) and will get asset grading based on remaining factors. The effect can be seen in column 2 (7 DAYS).
In case of all the factors are turned off, assets will be shown (BELOW) as usual with rating value 0.00 in the second column (e.g. 7 days).

![ALL OFF](https://lh3.googleusercontent.com/gRzAI8_UcGY3IzsFgwEWzo57nM8WSTv8ofo0DSbzrjgtcwGd0Uouh6y6WY9h6sLgWsTRuTNrZHRL4W40_Y8SbFYTE8XpTrnlAQW1YgLeTtcchUIpRkyd3Y9DTQCTuEerkon44X_2D1oOMKU-Db2orf1gf8QqZy5OJIMHjTd0ypv0hxAXAm9kFgFxZn_S0qnIWr-zzGdyyP6GGZO1l1s1I-dPzO57fww8plov0r6pIA69Trxqs3k-x7aghYXWgN9w2Vt_g7tXwvgvtsyFuhSyoHdNKK1QyGMll01C8QZMnAz4j3EfXQRf8Es8bK9kRn1eoAOeu9sx6NkhyF-qiL3FoqDNYWJXT-4MQDZRvPMmEztli6apH9DIYOykPVvi639VU9n_-muq3T09AYij90nGGsiWOn79qJ7hvhCHFxYjv1EUh8yceNBVqhg7pyk4tvvQbe5Ymp4tL_7m3UfK8y24LGmUNGbdmk3UMbGghSHboslAsVSxbAnF66XBbNe843sPDCl2YuXhOSpXpkCT30YuWRxglIOVozEoExLCIYrui-iglYAWsv47EmYCvjWs-rEY9Yqj8YIuPRfcysN6ADOV3O3nvNZiVJNALTV34HPqZWJ2FDFTVj9c-ZO4_cUXyG8=w1290-h372-no)
