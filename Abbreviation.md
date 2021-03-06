Метод - numberOfRow: 
```
protocol TableViewViewModelType {
    var numberOfRow: Int { get }
    func cellViewModel(forIndexPath indexPath: IndexPath) -> TableViewCellViewModelType?
}
```

Свойство - numberOfRow:

```
protocol TableViewViewModelType {
    func numberOfRow() -> Int
    func cellViewModel(forIndexPath indexPath: IndexPath) -> TableViewCellViewModelType?
}
```
