# Top-of-Book Ticker

You are building the **ticker** component of a **market data feed**: after every order book event, it must publish the current **top of book** (best **bid** and best **ask**).

## Problem Statement

You receive a sequence of events. Each event is one of:

- An `add` event with an `order_id`, a `side`, a `price`, and a `qty`: a new limit order enters the book. `side` is `'B'` for a bid (buy) or `'S'` for an ask (sell). Prices are integer ticks. `order_id` values of `add` events are unique.
- A `cancel` event with an `order_id`: the order leaves the book. A cancel may reference an id that was never added or was already cancelled; treat that as a no-op.

Implement `top_of_book(events)` returning one entry per event: the pair `(best_bid, best_ask)` immediately after applying that event. The best bid is the highest live bid price, the best ask is the lowest live ask price. A side with no live orders has no price. Order quantity never changes and does not affect the top of book in this problem.

```cpp
struct Event {
    std::string kind;        // "add" or "cancel"
    long long order_id = 0;
    char side = 0;           // 'B' or 'S'; unused on a cancel
    long long price = 0;
    long long qty = 0;
};

std::vector<std::pair<std::optional<long long>, std::optional<long long>>> top_of_book(
    const std::vector<Event>& events);
```

The `Event` struct is declared in the scaffold and the tests build the stream with it: an add is `{"add", 1, 'B', 100, 5}` and a cancel is `{"cancel", 1}`. Each result entry is `{best_bid, best_ask}`, with `std::nullopt` for a side with no live orders.

Orders are never matched against each other. A bid at or above the best ask does not trade: both orders stay live until they are cancelled, so the book can be **crossed** (best bid greater than or equal to best ask).

## Example

```cpp
std::vector<Event> events = {
    {"add", 1, 'B', 100, 5},
    {"add", 2, 'S', 102, 3},
    {"add", 3, 'B', 101, 2},
    {"cancel", 3},
};
top_of_book(events);
// {{100, std::nullopt}, {100, 102}, {101, 102}, {100, 102}}
```

## Constraints

- Up to 10⁶ events.
- Prices are positive integers; multiple live orders may share a price.
- Your solution must handle the event volume comfortably: recomputing the best price by scanning every live order on every event will not finish in time.

## Solution (C++)

```cpp
#include <optional>
#include <string>
#include <utility>
#include <vector>
#include <queue>
#include <unordered_map>
#include <unordered_set>

using namespace std;

// There is no matching is taking place but we will still use bid and ask heap as we need top price time priority. 
// priority queue with price, id for bid and ask with -ve seq for bid and bid as max heap. 
// unordered map to track live orders
// There is no ammend so, no seq is required in unordered map live orders

struct Event {
    string kind;
    long long order_id = 0;
    char side = 0;
    long long price = 0;
    long long qty = 0;
};


vector<pair<optional<long long>, optional<long long>>> top_of_book(
        const vector<Event>& events) {
    // Your code here
    using Entry = tuple<long long, long long, long long>;
    priority_queue<Entry> bid; // {price, -seq, id}
    priority_queue<Entry, vector<Entry>, greater<Entry>> ask; // {price, seq, id}
    unordered_set<long long> live_orders; // {id}
    vector<pair<optional<long long>, optional<long long>>> top_of_book;
    for(long long i=0; i<events.size(); i++){
        if(events[i].kind=="cancel"){
            if(live_orders.find(events[i].order_id)!=live_orders.end())
                live_orders.erase(events[i].order_id);
        }
        else if(events[i].kind=="add"){
            if(events[i].side=='B')
                bid.push({events[i].price, -i, events[i].order_id});
            else if(events[i].side=='S')
                ask.push({events[i].price, i, events[i].order_id});
            live_orders.insert(events[i].order_id);
        }


        while(!bid.empty() && live_orders.find(get<2>(bid.top()))==live_orders.end())
            bid.pop();
        while(!ask.empty() && live_orders.find(get<2>(ask.top()))==live_orders.end())
            ask.pop();
        
        if(bid.empty() && !ask.empty())
            top_of_book.push_back({ nullopt, get<0>(ask.top()) });
        else if(!bid.empty() && ask.empty())
            top_of_book.push_back({ get<0>(bid.top()), nullopt });
        else if(!bid.empty() && !ask.empty())
            top_of_book.push_back({ get<0>(bid.top()), get<0>(ask.top()) });
        else
            top_of_book.push_back({nullopt, nullopt});
    }


    return top_of_book;
}
```
