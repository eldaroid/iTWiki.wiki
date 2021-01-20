Если мы устанавливаем raw value type как Int, то Swift автоматически пронумерует case spades = 0, case hearts = 1, case diamonds = 2, case clubs = 3

    enum Suit: Int {
        case spades
        case hearts
        case diamonds
        case clubs
    }
Если мы устанавливаем raw value type как Int, то Swift автоматически пронумерует case spades = "spades", case hearts = "hearts", case diamonds = "diamonds", case clubs = "clubs"

    enum Suit: String {
        case spades
        case hearts
        case diamonds
        case clubs
    }