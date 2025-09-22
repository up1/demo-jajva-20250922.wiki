
## 1. Top 3 customers by spend (PAID orders)

With loop
```
double revenue = 0.0;
for (Order o : orders) {
    if (o.status() == Status.PAID && YearMonth.from(o.createdAt()).equals(targetMonth)) {
        revenue += o.total();
    }
}
```

With stream
```
double revenue2 = orders.stream()
    .filter(o -> o.status() == Status.PAID)
    .filter(o -> YearMonth.from(o.createdAt()).equals(targetMonth))
    .mapToDouble(Order::total)
    .sum();
```



## 2. Top 3 customers by spend (PAID orders)

With loop
```
public List<Map.Entry<String, Double>> getTop3TopSpenders(List<Order> orders) {
        Map<String, Double> spendByCustomer = new HashMap<>();
        for (Order o : orders) {
            if (o.status() == Status.PAID) {
                spendByCustomer.merge(o.customerId(), o.total(), Double::sum);
            }
        }
        // sort by value desc, take top 3
        List<Map.Entry<String, Double>> top3 = new ArrayList<>(spendByCustomer.entrySet());
        top3.sort(Map.Entry.<String, Double>comparingByValue().reversed());
        top3 = top3.stream().limit(3).toList();

        for (Map.Entry<String, Double> stringDoubleEntry : top3) {
            System.out.println(stringDoubleEntry);
        }

        return top3;
}
```

With stream
```
List<Map.Entry<String, Double>> top3v2 =
    orders.stream()
          .filter(o -> o.status() == Status.PAID)
          .collect(Collectors.groupingBy(Order::customerId,
                   Collectors.summingDouble(Order::total)))
          .entrySet()
          .stream()
          .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
          .limit(3)
          .toList();

```

## 3. Find the earliest overdue NEW order

With loop
```
Order earliest = null;
for (Order o : orders) {
    if (o.isOverdue(today)) {
        if (earliest == null || o.createdAt().isBefore(earliest.createdAt())) {
            earliest = o;
        }
    }
}
```

With Stream
```
Optional<Order> earliest2 =
    orders.stream()
          .filter(o -> o.isOverdue(today))
          .min(Comparator.comparing(Order::createdAt));
```