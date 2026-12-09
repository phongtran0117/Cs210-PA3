# PA3 Reflection

## 1. The [] trap

If `indexOf` were changed to `return index_[name];`, it would not even compile. `indexOf` is a `const` function, so inside it `index_` is const too, and `[]` is not allowed on a const map because `[]` can add a key. The compiler stops with "passing const std::unordered_map ... discards qualifiers."

If it did compile (for example, if the function were not const), the program would break right away, because `[]` never says "not found." When a name is missing, it quietly adds that name to `index_` with the value 0 and returns 0.

- In `load`, the very first PERSON line would fail. Checking whether "Ava" is already in the network would add `"Ava" -> 0` and return 0, which is not -1, so the program would print `Error: Ava is listed twice.` and stop.
- Even if loading worked, a user typing a name that doesn't exist, like Zed, would add `"Zed" -> 0` to `index_`. Vertex 0 is Ava, so Zed would be treated as Ava instead of printing `Error: Zed is not in the network.` Every typo would add another fake name, so `index_.size()` would keep growing and "Names in index" would stop matching "People."

That is why `indexOf` uses `count` to check first and `at` to read. Neither one ever adds anything.

## 2. Two shortest paths

Kai and Nia have two shortest paths, both 3 friendships long: Kai -> Luz -> Milo -> Nia and Kai -> Jade -> Milo -> Nia. My program prints `Kai -> Luz -> Milo -> Nia`.

That comes from `addEdge` putting every new neighbor at the front of the chain. `FRIENDS Jade Kai` comes first in the file and `FRIENDS Kai Luz` comes later, so Luz ends up at the front of Kai's chain: Kai: Luz, Jade. BFS visits neighbors in chain order, so it enqueues Luz before Jade. Luz gets dequeued first, and Milo is in Luz's chain, so BFS reaches Milo from Luz and sets `parent[Milo]` to Luz. When Jade is processed later, Milo already has a distance, so BFS skips him. Nia is then reached from Milo. Following `parent` back from Nia gives Nia, Milo, Luz, Kai, and flipping that gives the printed path. If `addEdge` added to the back of the chain instead, the path would go through Jade.

## 3. BFS or DFS

BFS handles everyone 1 step away before anyone 2 steps away, because the queue is first in, first out. So the first time BFS reaches someone, it is always by the fewest friendships, which is exactly what degrees of separation needs. DFS goes as deep as it can down one path before backing up, so the first time it reaches someone can be through a long detour.

Example: Ava is friends with Ben and Cruz, and Ben is also friends with Cruz. The shortest path from Ava to Cruz is 1, since they are direct friends. But if DFS happened to try Ben first, it would go Ava -> Ben -> Cruz and report 2. In a bigger loop, like 10 people in a circle, DFS could go the long way around the whole circle when the person it's looking for is right next to the start in the other direction.

## 4. Big O

**degreesOfSeparation: O(V + E).** Setting up `dist` and `parent` is O(V). BFS puts each person in the queue at most once, which is O(V), and walks each person's chain once. Every friendship shows up in two chains, so walking all the chains is O(E). Building and printing the path is at most O(V).

**load, on average: O(P + F).** Each PERSON line does one lookup and one insert in `index_`, both O(1) on average. Each FRIENDS line does two lookups, also O(1) on average. One detail: `addEdge` calls `hasEdge` to reject duplicates, and that walks one chain, so each FRIENDS line also costs O(degree). In a normal social network people have a small number of friends, so it stays close to O(P + F).

**If every name landed in the same bucket,** every lookup would have to walk one long chain of all the names stored so far, so each lookup would be O(P) instead of O(1). The PERSON lines would cost 1 + 2 + ... + P = O(P²), and each FRIENDS line would cost O(P), so `load` would be O(P² + F·P).

## 5. Double pointers

**What is the same:** `adj_` (`Node<int>**`) and PA2's `choices_` (`Scene<T>**`) are both a pointer to an array of pointers. Both are made with `new X*[size]`, every slot starts as `nullptr`, and when cleaning up I delete what each slot points to first and then free the array itself with `delete[]`. Both need the double pointer because the size of the array is only known when the program runs.

**What is different:** In PA2, every Scene had its own `choices_` array, sized exactly to its number of choices (an ending had no array at all), and each slot pointed straight to one child Scene, which made a tree. In PA3, there is one `adj_` array for the whole graph, and each slot is the head of a linked chain of Nodes, where each Node holds one neighbor.

**Why `adj_` is sized to capacity and not to the number of friendships:** `adj_` has one slot per person, not per friendship. The slot number is the vertex number, so `adj_[v]` has to exist for every person who could be added, up to `MAX_PEOPLE`. Friendships don't need slots, because they live in the chains as Nodes, and a chain can grow to any length by adding at the front. A person with 0 friends and a person with 10 friends both use exactly one slot.

## 6. My network

My network is Naruto themed, with 15 people and 16 friendships in two separate groups: 10 Hidden Leaf ninja connected in a long line from Konohamaru to Shino, and 5 Akatsuki members in their own loop.

What the program told me:

- **Degrees of separation:** Konohamaru to Shino is 8 steps: Konohamaru -> Iruka -> Kakashi -> Gai -> Lee -> Neji -> Hinata -> Kiba -> Shino. Naruto and Itachi are not connected, because they are in different groups.
- **Friend suggestions:** Konohamaru gets `Kakashi (2 mutual)`, through Naruto and Iruka.
- **Friend groups:** 2. Group 1 has the 10 Leaf ninja and Group 2 has the 5 Akatsuki.

What I didn't expect:

- The path went through Iruka, not Naruto. Both are one step from Kakashi, so both paths are equally short, but Iruka was added to Konohamaru's chain last, so he is at the front and BFS reached Kakashi through him first. It's the same reason as question 2.
- Network stats says Kakashi has the most friends, but Pain and Kisame also have 3. `printStats` only switches to a new leader when someone has strictly more friends, so in a tie, whoever comes first in the file wins.

## Hash Report

### Sample network (`sdsu_network.txt`)

```
Names: 17
Buckets: 29
Load factor: 0.586207
Bucket 2: ## Dani Ivan
Bucket 5: ## Ben Eli
Bucket 6: # Gus
Bucket 7: # Omar
Bucket 11: # Kai
Bucket 15: ## Hana Priya
Bucket 16: ### Fatima Jade Nia
Bucket 17: ## Ava Milo
Bucket 21: # Luz
Bucket 26: # Cruz
Bucket 27: # Quinn
Longest chain: 3
```

### My network (`my_network.txt`)

```
Names: 15
Buckets: 29
Load factor: 0.517241
Bucket 3: ## Pain Konan
Bucket 5: ## Konohamaru Shino
Bucket 7: # Hinata
Bucket 9: # Lee
Bucket 11: # Neji
Bucket 14: # Iruka
Bucket 15: # Naruto
Bucket 18: # Kakashi
Bucket 20: # Kisame
Bucket 21: # Gai
Bucket 22: # Itachi
Bucket 23: # Kiba
Bucket 24: # Deidara
Longest chain: 2
```

### Rehashing experiment

I copied my network into `rehash_test.txt` and added PERSON lines one at a time (Sasuke, Sakura, Shikamaru, and so on), running option 5 after each one to watch the bucket count.

It took **15 more names** for Buckets to change, so it changed when the 30th name was added.

| | Names | Buckets | Load factor |
|---|---|---|---|
| Right before (14 added) | 29 | 29 | 1 |
| Right after (15 added) | 30 | 59 | 0.508475 |

**What happened:** with 29 names in 29 buckets, the load factor was exactly 1.0, which is as full as `unordered_map` lets itself get. Adding the 30th name would have pushed the load factor over 1.0, so the map did **rehashing**: it made a new, bigger bucket array (59 buckets, about double, and a prime number) and moved every name into it. Each name's bucket is its hash mod the number of buckets, so when the bucket count changed from 29 to 59, every name had to be placed again, and most of them landed in different buckets. That dropped the load factor from 1 back down to about 0.51, which keeps the chains short so lookups stay O(1) on average.

Rehashing is O(n) because every name moves, but it only happens when the table fills up (at 14, 30, 60... names), so on average each insert is still O(1). One thing I noticed is that the longest chain actually went from 3 to 4 after rehashing, even though the load factor dropped by half. A lower load factor means the chains are shorter on average, but where each name lands is still up to the hash function, so one bucket can still get unlucky.
