### pivot_wider using col_ids, as grouping var

```
test <- warpbreaks

test1 <- test %>%
  mutate(id = row_number()) %>%
  relocate(id) %>% # best for "pseudo-random" ids
  relocate(tension, .after = "id")
  
test2 <- test1 %>%
  slice_tail(n = 15)

test3 <- test2 %>%
  pivot_wider(id_cols = id, names_from = wool, values_from = breaks)
# not definitive


test4 <- test1 %>%
  pivot_wider(id_cols = id, names_from = wool, values_from = breaks)

test5 <- test1 %>%
  pivot_wider(id_cols = c(id, tension), names_from = wool, values_from = breaks)
```
