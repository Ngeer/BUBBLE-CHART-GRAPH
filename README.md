# BUBBLE-CHART-GRAPH

Example R script to create the bubble chart using ggplot2 and dplyr.

```r
library(ggplot2)
library(dplyr)

## ---------------------------
## Data
## ---------------------------
PT <- data.frame(
  Mechanism = c(
    "Efflux Pump",
    "Outer Membrane Channel",
    "Repair mechanism",
    "Transcriptional Regulator",
    "Two-Component system"
  ),
  Total_hits = c(281, 6, 63, 3, 13),
  Unique_genes = c(29, 1, 1, 1, 4)
)

## ---------------------------
## Plot
## ---------------------------
ggplot(PT, aes(x = Mechanism, y = Total_hits)) +
  
  ## Smooth vector bubbles
  geom_point(
    aes(size = Unique_genes, fill = Mechanism),
    shape = 21,
    color = "black",
    stroke = 1,
    alpha = 1
  ) +
  
  ## Labels (explicit positioning)
  geom_text(
    aes(
      label = Total_hits,
      vjust = case_when(
        Mechanism == "Efflux Pump" ~ 0.5,
        Mechanism == "Two-Component system" ~ -5,
        TRUE ~ -1.3
      )
      ),
    fontface = "bold",
    size = 5
  ) +
  
  ## Bubble size legend
  scale_size_continuous(
    name = "Unique genes (bubble size)",
    range = c(5, 26),
    breaks = c(1, 4, 29)
  ) +
  
  ## Colors
  scale_fill_manual(
    name = "Mechanism",
    values = c(
      "Efflux Pump" = "#4B145B",
      "Outer Membrane Channel" = "#2E4E7E",
      "Repair mechanism" = "#1E8E8B",
      "Transcriptional Regulator" = "#4CAF50",
      "Two-Component system" = "#E6D600"
    )
  ) +
  
  ## Titles & caption
  labs(
    title = "Surfactant Resistance Mechanisms",
    x = "Mechanism",
    y = "Total hits",
    caption = "Efflux Pump (n=29) • Outer Membrane Channel (n=1) • Repair mechanism (n=1) • Transcriptional Regulator (n=1) • Two-Component system (n=4)"
  ) +
  
  ## Y-axis spacing
  scale_y_continuous(
    limits = c(0, 420),
    breaks = seq(0, 400, 100),
    expand = expansion(mult = c(0.05, 0.1))
  ) +
  
  ## Grey smooth legend bubbles
  guides(
    size = guide_legend(
      override.aes = list(
        fill = "grey70",
        color = "grey40",
        shape = 21,
        stroke = 1,
        alpha = 1
      )
    )
  ) +
  
  ## Theme
  theme_classic(base_size = 14) +
  theme(
    plot.title = element_text(face = "bold", size = 20, hjust = 0.5),
    axis.title = element_text(face = "bold"),
    axis.text.x = element_text(face = "bold", angle = 40, hjust = 1),
    legend.position = "right"
  )
```

Notes:
- This README includes the minimal required libraries: ggplot2 and dplyr.
- To render the plot, run the above code in an R session with the listed packages installed.