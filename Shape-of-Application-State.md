me {
    _id: ID
    email: String
    name: String
    watchList: [watchListItem]
}
watchListItem {
    _id: ID
    stock: Stock
    addDate: Date
    addPrice: Number
    noOfShares: INT
}
stock {
    _id: ID
    ticker: String
    currentPrice: Number
    company: Company
    dividend: Number
    yield: Number
    historicalData: HistoricalData
}
historicalData {
    _id: ID
    open: Number
    dayHigh: Number 
    dayLow: Number  
    volume: INT
}
company {
    _id: ID
    name: String
    desc: String
    industry: String
}
mutations:{
    login(
        email: String
        password: String
    ),
    signup(
        email: String
        name: String
        password: String
    )
}
