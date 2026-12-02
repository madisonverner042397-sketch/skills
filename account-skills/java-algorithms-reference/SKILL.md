---
name: "java-algorithms-reference"
description: "Catalog of educational Java algorithm implementations in TheAlgorithms/Java (backtracking, bit manipulation, ciphers, compression, conversions, data structures, graphs, ML, sorts, strings, audio filters, etc.). Use to look up, review, or adapt one."
---

# Java Algorithms Reference (TheAlgorithms/Java)

A map of the educational implementations in the public `TheAlgorithms/Java` repo, with entry points, so you can find the right class quickly.

## When to use
- User asks about a specific algorithm implemented in Java
- Needs the source or a walkthrough of an educational implementation
- Adapting or reviewing code from TheAlgorithms/Java

## Getting the source
Files live at `src/main/java/com/thealgorithms/<package>/<Class>.java`; tests at `src/test/java/com/thealgorithms/<package>/<Class>Test.java`. Fetch with `gh api repos/TheAlgorithms/Java/contents/<path>` or WebFetch on the raw GitHub URL. Package names match the section headings below in lowercase (`backtracking`, `bitmanipulation`, `ciphers`, `compression`, `conversions`, `datastructures`, `audiofilters`, `divideandconquer`, `graph`, `lineclipping`, `machinelearning`, `maths`, `matrix`, `misc`, `others`, `prefixsum`, `puzzlesandgames`, `randomized`, `strings`, `geometry`, `io`, `recursion`, `scheduling`, `searches`, `slidingwindow`, `sorts`, `stacks`, `streaming`). If a file isn't where expected, search the repo tree.

## Caveats
- Educational code; not production-hardened. Say so when the user is building something real, and point at a maintained library where one exists (especially for ciphers/crypto).
- Many classes carry complexity notes in Javadoc.
- Line-clipping classes import from `com.thealgorithms.lineclipping.utils`; adjust packages when extracting standalone.
- Audio filter classes are not thread-safe.

---

## Backtracking
- `AllPathsFromSourceToTarget` — all simple paths in a directed graph (DFS + backtracking). `allPathsFromSourceToTarget(int vertices, int[][] edges, int source, int destination)`
- `ArrayCombination` — combinations of length k from 0..n-1. `combination(int n, int k)`
- `Combination` — combinations of length n from a generic sorted array. `combination(T[] arr, int n)`
- `CombinationSum` — combinations summing to target with reuse. `combinationSum(int[] candidates, int target)`
- `CrosswordSolver` — place words H/V by backtracking. `solveCrossword(char[][] puzzle, Collection<String> words)`
- `FloodFill` — 8-directional region fill. `floodFill(int[][] image, int x, int y, int newColor, int oldColor)`
- `KnightsTour` — 8×8 with Warnsdorff's heuristic. `resetBoard()` then `solve(row, column, count)`
- `MColoring` — M-colorability check. `isColoringPossible(ArrayList<Node> nodes, int n, int m)`
- `MazeRecursion` — recursive maze solving, two direction strategies. `solveMazeUsingFirstStrategy` / `solveMazeUsingSecondStrategy`
- `NQueens` — all N-queens placements. `getNQueensArrangements(int queens)`
- `ParenthesesGenerator` — valid parenthesis combinations. `generateParentheses(int n)`
- `Permutation` — all permutations of a generic array. `permutation(T[] arr)`
- `PowerSum` — ways to write target as sum of unique naturals to a power. `new PowerSum().powSum(int targetSum, int power)`
- `RatInAMaze` — all paths top-left→bottom-right in a binary maze. `findPaths(int[][] maze)`
- `SubsequenceFinder` — all subsequences of a list. `generateAll(List<T> sequence)`
- `SudokuSolver` — 9×9 solver (0 = empty). `solveSudoku(int[][] board)`
- `UniquePermutation` — unique permutations of a string with duplicates. `generateUniquePermutations(String input)`
- `WordPatternMatcher` — pattern↔substring bijection check. `matchWordPattern(String pattern, String inputString)`
- `WordSearch` — word exists in a char board via adjacent cells. `new WordSearch().exist(char[][] board, String word)`

## Bit Manipulation
- `BcdConversion` — `bcdToDecimal(int)`, `decimalToBcd(int)`
- `BinaryPalindromeCheck` — `isBinaryPalindrome(int x)`
- `BitRotate` — circular 32-bit rotations. `rotateLeft(int, int)`, `rotateRight(int, int)`
- `BitSwap` — swap two bit positions. `bitSwap(int data, int posA, int posB)`
- `BitwiseGCD` — Stein's binary GCD (long and BigInteger). `gcd(long, long)`, `gcdBig(...)`
- `BooleanAlgebraGates` — AND/OR/NOT/XOR/NAND/NOR as evaluable nested classes
- `ClearLeftmostSetBit` — `clearLeftmostSetBit(int num)`
- `CountBitsFlip` — bits differing between two numbers. `countBitsFlip(long a, long b)`
- `CountLeadingZeros` — `countLeadingZeros(int num)`
- `CountSetBits` — total set bits in 1..n, O(log n). `countSetBits(int n)`
- `FindNthBit` — `findNthBit(int num, int n)` (1-based)
- `FirstDifferentBit` — `firstDifferentBit(int x, int y)` (0-based)
- `GenerateSubsets` — power set via bitmasks. `generateSubsets(int[] set)`
- `GrayCodeConversion` — `binaryToGray(int)`, `grayToBinary(int)`
- `HammingDistance` — `hammingDistance(int x, int y)`
- `HigherLowerPowerOfTwo` — `nextHigherPowerOfTwo(int)`, `nextLowerPowerOfTwo(int)`
- `HighestSetBit` — `findHighestSetBit(int num)` (Optional, 0-based)
- `IndexOfRightMostSetBit` — `indexOfRightMostSetBit(int n)` (-1 if zero)
- `IsEven` — `isEven(int)`
- `IsPowerTwo` — `isPowerTwo(int)`
- `LowestSetBit` — `isolateLowestSetBit(int)`, `clearLowestSetBit(int)`
- `ModuloPowerOfTwo` — x % 2^n via mask. `moduloPowerOfTwo(int x, int n)`
- `NextHigherSameBitCount` — `nextHigherSameBitCount(int n)`
- `NumberAppearingOddTimes` — XOR trick. `findOddOccurrence(int[] arr)`
- `NumbersDifferentSigns` — `differentSigns(int, int)`
- `OneBitDifference` — `differByOneBit(int x, int y)`
- `OnesComplement` — `onesComplement(String binary)`
- `ParityCheck` — `checkParity(int n)`
- `SwapAdjacentBits` — `swapAdjacentBits(int num)`
- `SingleElement` — element appearing once (others twice). `findSingleElement(int[] arr)`
- `ReverseBits` — `reverseBits(int n)`
- `TwosComplement` — `twosComplement(String binary)`
- `Xs3Conversion` — Excess-3. `xs3ToBinary(int)`, `binaryToXs3(int)`

## Ciphers
- `ADFGVXCipher` — Polybius + columnar transposition. `new ADFGVXCipher().encrypt(plaintext, key)` / `decrypt`
- `AES` — educational AES-128 single block. `AES.encrypt(BigInteger plainText, BigInteger key)` / `decrypt`
- `AESEncryption` — AES-GCM via standard Java crypto API. `getSecretEncryptionKey()`, `encryptText`, `decryptText`
- `AffineCipher` — fixed a=17, b=20. `encryptMessage(char[])`, `decryptCipher(String)`
- `AtbashCipher` — `new AtbashCipher(String).convert()`
- `Autokey` — `new Autokey().encrypt(plaintext, keyword)` / `decrypt`
- `BaconianCipher` — `new BaconianCipher().encrypt(plaintext)` / `decrypt`
- `Blowfish` — `new Blowfish().encrypt(plainText, key)` / `decrypt`
- `Caesar` — `new Caesar().encode(message, shift)`, `decode`, `bruteforce`
- `ColumnarTranspositionCipher` — `encrypt(word, keyword)`, `decrypt()`
- `DES` — `new DES(key).encrypt(message)` / `decrypt`
- `DiffieHellman` — `calculatePublicValue()`, `calculateSharedSecret(...)`
- `ECC` — educational elliptic-curve crypto. `new ECC(bits).encrypt(message)` / `decrypt(ECPoint[])`
- `ElGamalCipher` — safe primes + generator validation. `generateKeys(bitLength)`, `encrypt`, `decrypt`
- `HillCipher` — `new HillCipher().encrypt(message, int[][] keyMatrix)` / `decrypt`
- `HorsSignature` — HORS few-time signatures. `sign(byte[])`, `verify(...)`
- `LWEEncryption` — toy Learning-With-Errors PKE. `encrypt(byte[])` / `decrypt`
- `LamportSignature` — `generateKeyPair().sign(byte[])`, `verify`
- `MerkleSignatureScheme` — Merkle tree over Winternitz OTS. `sign`, `verify`
- `MonoAlphabetic` — 26-char key. `encrypt(data, key)` / `decrypt`
- `OneTimePadCipher` — `generateKey(length)`, `encrypt`, `decrypt`
- `PermutationCipher` — block transposition. `encrypt(plaintext, int[] key)` / `decrypt`
- `PlayfairCipher` — `new PlayfairCipher(key).encrypt(plaintext)` / `decrypt`
- `ProductCipher` — substitution + transposition demo in `main`
- `RailFenceCipher` — `new RailFenceCipher().encrypt(str, rails)` / `decrypt`
- `RSA` — `new RSA(bits).encrypt(message)` / `decrypt`
- `SimpleSubCipher` — `encode(message, cipherSmall)` / `decode`
- `Vigenere` — `new Vigenere().encrypt(message, key)` / `decrypt`
- `WinternitzSignature` — `sign(byte[])`, `verify`
- `XORCipher` — hex output. `encrypt(plainText, key)` / `decrypt`

## Compression
- `ArithmeticCoding` (BigDecimal) — `compress(String)` / `decompress`
- `BurrowsWheelerTransform` — `transform(String)` / `inverseTransform`
- `HuffmanCoding` — `new HuffmanCoding(String).encode(String)` / `decode`
- `LZ77`, `LZ78`, `LZW` — `compress(String)` / `decompress`
- `MoveToFront` — `transform(String, String)` / `inverseTransform`
- `RunLengthEncoding` — `compress(String)` / `decompress`
- `ShannonFano` — `generateCodes(String text)`

## Conversions
- `AffineConverter` — y = slope·x + intercept, with `invert()` and `compose(...)`
- `AnyBaseToAnyBase` — bases 2–36. `base2base(String n, int b1, int b2)`
- `AnyBaseToDecimal` — `convertToDecimal(String input, int radix)`
- `AnytoAny` — bases 2–10 via decimal. `convertBase(int, int, int)`
- `Base64` — `encode(byte[]/String)`, `decode(String)`
- `BinaryToDecimal` — `binaryToDecimal(long)`, `binaryStringToDecimal(String)`
- `BinaryToHexadecimal` — `binToHex(int)`
- `BinaryToOctal` — `convertBinaryToOctal(int)`
- `CoordinateConverter` — `cartesianToPolar`, `polarToCartesian`
- `DecimalToAnyBase` — `convertToAnyBase(int decimal, int base)`
- `DecimalToBinary` — `convertUsingConventionalAlgorithm(int)`, `convertUsingBitwiseAlgorithm(int)`
- `DecimalToHexadecimal` — `decToHex(int)`
- `DecimalToOctal` — `convertToOctal(int)`
- `HexaDecimalToBinary` — 8-bit padded. `new HexaDecimalToBinary().convert(String)`
- `HexaDecimalToDecimal` — `getHexaToDec(String)`
- `IPConverter` — `ipToBinary(String)`, `binaryToIP(String)`
- `IPv6Converter` — `ipv4ToIpv6`, `ipv6ToIpv4`
- `IntegerToEnglish` — `integerToEnglishWords(int)`
- `IntegerToRoman` — `integerToRoman(int)`
- `MorseCodeConverter` — `textToMorse`, `morseToText`
- `OctalToDecimal` — `convertOctalToDecimal(String)`
- `OctalToHexadecimal` — `octalToDecimal(String)`, `decimalToHexadecimal(int)`
- `PhoneticAlphabetConverter` — NATO. `textToPhonetic(String)`
- `RgbHsvConversion` — `hsvToRgb`, `rgbToHsv`
- `RomanToInteger` — `romanToInt(String)`
- `TemperatureConverter` — `celsiusToFahrenheit(double)` etc.
- `TimeConverter` — `convertTime(double, String, String)`
- `TurkishToLatinConversion` — `convertTurkishToLatin(String)`
- `UnitConversions` — preconfigured temperature via AffineConverter. `UnitConversions.TEMPERATURE.convert(...)`
- `UnitsConverter` — affine converter with auto inverses/transitive. `new UnitsConverter(Map).convert(from, to, value)`
- `WordsToNumber` — `convert(String numberInWords)`

## Data Structures
- `Bag` — unordered multiset. `add`, `contains`, `iterator`
- `BloomFilter` — `new BloomFilter<T>(int, int).insert(T)`, `contains(T)`
- `CircularBuffer` — fixed ring buffer, overwrites oldest. `put`, `get`
- `SlidingWindowAggregator` — O(1) amortised windowed aggregate. `of(...)`, `add`, `aggregate`
- `DynamicArray` — resizable array with iterator/stream and fail-fast checks
- Caches: `LRUCache` (O(1)), `MRUCache`, `FIFOCache` (thread-safe, TTL, Builder), `RRCache` (random replacement, thread-safe, TTL, Builder)
- CRDTs: `GCounter`, `PNCounter`, `GSet`, `TwoPSet`, `LWWElementSet`, `ORSet` — each with `merge(...)`
- Union-find: `DisjointSetUnion` (path compression + union by rank), `DisjointSetUnionBySize`, `Node`

## Audio Filters (`audiofilters`)
- `EMAFilter` — exponential moving average. `new EMAFilter(double alpha)` with `0 < alpha <= 1`; `apply(double[] audioSignal)`. Formula: `EMA = alpha*current + (1-alpha)*previousEMA`.
- `IIRFilter` — N-order infinite impulse response, inputs normalized to [-1, 1]. `new IIRFilter(int order)`, `setCoeffs(double[] aCoeffs, double[] bCoeffs)` (denominator/numerator), `process(double sample)` one sample at a time with history buffers. EMA is a special case of IIR.

## Divide and Conquer
- `BinaryExponentiation` — O(log b) power. `calculatePower(long x, long y)` (static recursive), instance `power(long n, long m)`
- `ClosestPair` — O(n log n) closest pair of 2D points; construct with count, populate, sort, then `closestPair`
- `CountingInversions` — `countInversions(int[] arr)`
- `MedianOfTwoSortedArrays` — `findMedianSortedArrays(int[] nums1, int[] nums2)`
- `SkylineAlgorithm` — maximal points under dominance; `produceSubSkyLines(ArrayList<Point>)`
- `StrassenMatrixMultiplication` — n power of 2. `new StrassenMatrixMultiplication().multiply(int[][] a, int[][] b)`
- `TilingProblem` — L-trominoes on 2^n board with one hole. `solveTiling(int size, int missingRow, int missingCol)`

## Graph
- `AccountMerge` — merge accounts sharing emails (union-find)
- `BronKerbosch` — maximal cliques
- `ConstrainedShortestPath` — resource-constrained shortest path
- `Dinic` — max flow. `Dinic.maxFlow(int[][] capacity, int source, int sink)`
- `Edmonds` — blossom algorithm, general max matching
- `EdmondsKarp` — BFS Ford-Fulkerson max flow
- `GomoryHuTree` — all-pairs min cuts
- `HierholzerAlgorithm` / `HierholzerEulerianPath` — Eulerian circuits / paths
- `HopcroftKarp` — bipartite max matching. `maxMatching()`
- `HungarianAlgorithm` — assignment problem
- `PredecessorConstrainedDfs`
- `PushRelabel` — max flow
- `StoerWagner` — global min cut. `findMinCut(int[][] graph)`
- `StronglyConnectedComponentOptimized`
- `TarjanBridges` — bridges in undirected graph
- `TravelingSalesman` — exact + heuristic TSP
- `YensKShortestPaths`
- `ZeroOneBfs` — 0-1 BFS

## Line Clipping
- `CohenSutherland` — `new CohenSutherland(xMin, yMin, xMax, yMax).cohenSutherlandClip(Line)`
- `LiangBarsky` — `new LiangBarsky(xMin, yMin, xMax, yMax).liangBarskyClip(Line)`
- `utils/Line`, `utils/Point` — helper types

## Machine Learning
- `KNearestNeighbors` — `new KNearestNeighbors(k).fit(features, labels)`, `predict`
- `LinearRegression` — gradient descent. `new LinearRegression(learningRate, epochs).fit(x, y)`, `predict`
- `MultinomialNaiveBayesClassifier` — optional Laplace smoothing. `new ...(alpha).fit(features, labels)`, `predict`
- `Perceptron` — `new Perceptron(learningRate, maxEpochs).fit(features, labels)`, `predict`

## Maths (100+ classes, incl. `maths/Prime`)
- Number theory: `GCD`, LCM, `PrimeCheck`, `MillerRabinPrimalityCheck`, `PrimeFactorization`, Euler's totient, `ChineseRemainderTheorem`, Extended Euclidean
- Sequences: Fibonacci variants, Catalan, Bell, Lucas, Padovan, Jacobsthal, Leonardo
- Special numbers: Perfect, abundant, amicable, happy, Harshad, Kaprekar, Armstrong, automorphic, Dudeney
- Numerical / linear algebra: `FFT`, Bluestein FFT, convolution, determinant, Euler method, Neville interpolation, Chebyshev iteration
- Statistics & geometry: means, median, mode, area, perimeter, Heron's formula, distances
- Other: `Factorial`, binomial coefficients, Karatsuba, Josephus, Collatz, aliquot sum, magic squares

## Matrix (incl. `matrixexponentiation`, `utils`)
`InverseOfMatrix`, `LUDecomposition`, `QRDecomposition`, `MatrixMultiplication`, `MatrixRank`, `MatrixTranspose`, `MedianOfMatrix`, `MirrorOfMatrix`, `PrintAMatrixInSpiralOrder`, `RotateMatrixBy90Degrees`, `SolveSystem`, `StochasticMatrix`, `MatrixExponentiationFibonacci`, `MatrixUtil`

## Misc
`ColorContrastRatio`, `MapReduce`, `MedianOfRunningArray` (+ Byte/Double/Float/Integer/Long variants), `RangeInSortedArray`, `ShuffleArray` (Fisher-Yates), `Sparsity`, `TwoSumProblem`, `ThreeSumProblem`

## Others
`ArrayLeftRotation`, `ArrayRightRotation`, `BFPRT` (median of medians), `BankersAlgorithm`, `BoyerMoore`, `BrianKernighanAlgorithm`, `CRC16`, `CRC32`, `CRCAlgorithm`, `Conway`, `Damm`, `FloydTriangle`, `GaussLegendre`, `Huffman`, `InsertDeleteInArray`, `IterativeFloodFill`, `KochSnowflake`, `LineSweep`, `LinearCongruentialGenerator`, `Luhn`, `Mandelbrot`, `MaximumSumOfDistinctSubarraysWithLengthK`, `MemoryManagementAlgorithms`, `MiniMaxAlgorithm`, `MosAlgorithm`, `PageRank`, `PasswordGen`, `PerlinNoise`, `QueueUsingTwoStacks`, `SkylineProblem`, `TwoPointers`, `Verhoeff`

## Prefix Sum
`PrefixSum` (1D), `PrefixSum2D`, `DifferenceArray` (range update + point query), `RangeSumQuery`, `SubarraySumEqualsK` (prefix sums + hashmap)

## Puzzles and Games
`TowerOfHanoi`, `WordBoggle`

## Randomized
`KargerMinCut`, `MonteCarloIntegration`, `RandomizedClosestPair`, `RandomizedMatrixMultiplicationVerification` (Freivalds), `RandomizedQuickSort`, `ReservoirSampling`

## Strings (incl. `zigZagPattern`)
- Matching: `KMP`, `RabinKarp`, `AhoCorasick`, `HorspoolSearch`, `ZAlgorithm`, `StringMatchFiniteAutomata`
- Palindromes & patterns: `Manacher` (`longestPalindrome(s)`), `Palindrome`, `Pangram`, `Isogram`, `Isomorphic`
- Manipulation: `ReverseString`, `ReverseWordsInString`, `Rotation`, `RemoveDuplicateFromString`, `RemoveStars`, `MoveHashToEnd`, `StringCompression`
- Subsequences & prefixes: `ReturnSubsequence`, `LongestCommonPrefix`, `LongestCommonSubstring`, `LongestNonRepetitiveSubstring`, `SuffixArray`, `KasaiAlgorithm`
- Other: `Anagrams`, `WordLadder`, `MyAtoi`, `LetterCombinationsOfPhoneNumber`, `ZigZagPattern`, `TitleCase`, `TopKFrequentWords`

## Geometry
`BentleyOttmann`, `BresenhamLine`, `ConvexHull`, `DDALine`, `GrahamScan`, `Haversine`, `LineIntersection`, `MidpointCircle`, `MidpointEllipse`, `Point` (polar order + orientation), `WusLine` (Xiaolin Wu anti-aliased)

## IO
`BufferedReader` — custom reader with peek and block reads. `new BufferedReader(byte[] / InputStream)`

## Recursion
`DiceThrower`, `FactorialRecursion`, `FibonacciSeries`, `GenerateSubsets`, `SylvesterSequence`

## Scheduling (incl. `diskscheduling`)
- CPU: `FCFSScheduling`, `SJFScheduling`, `SRTFScheduling`, `RRScheduling`, Preemptive/NonPreemptive Priority, `MLFQScheduler`, `EDFScheduling`, `LotteryScheduling`, `FairShareScheduling`, `ProportionalFairScheduling`, `HighestResponseRatioNextScheduling`, `AgingScheduling`, `GangScheduling`
- Disk: `ScanScheduling`, `LookScheduling`, `CircularScanScheduling`, `CircularLookScheduling`, `SSFScheduling`

## Searches
- Linear and binary search variants (iterative, recursive, rotated, order-agnostic, 2D, square-root)
- `InterpolationSearch`, `JumpSearch`, `ExponentialSearch`, `FibonacciSearch`, `TernarySearch`
- String: `BoyerMoore`, `KMPSearch`, `RabinKarpAlgorithm`
- Graph: `BreadthFirstSearch`, `DepthFirstSearch`
- Other: `QuickSelect`, `MonteCarloTreeSearch`, `UnionFind`, `LowerBound`/`UpperBound`, `SaddlebackSearch`, `BM25InvertedIndex`

## Sliding Window
`CountDistinctElementsInWindow`, `CountNiceSubarrays`, `LongestSubarrayWithSumLessOrEqualToK`, `LongestSubstringWithoutRepeatingCharacters`, `MaxSumKSizeSubarray`, `MaximumSlidingWindow`, `MinSumKSizeSubarray`, `MinimumWindowSubstring`, `ShortestCoprimeSegment`

## Sorts (~58 classes)
Comparison: Bubble, Quick, Merge, Heap, Insertion, Selection, Shell, Tim. Non-comparison: Counting, Radix, Bucket, Pigeonhole. Hybrid/specialized: Dutch National Flag, Dual-Pivot Quick, Introspective, Adaptive Merge. Others: Bitonic, Smooth, Tree, Topological, plus novelties (Bogo, Slow, Stalin). Most implement a shared `SortAlgorithm` interface.

## Stacks
- Expression conversion/evaluation: `InfixToPostfix`, `InfixToPrefix`, `PostfixEvaluator`, `PrefixEvaluator`, `PostfixToInfix`, `PrefixToInfix`
- Brackets: `BalancedBrackets`, `ValidParentheses`, `DuplicateBrackets`
- Next greater/smaller: `NextGreaterElement`, `NextSmallerElement`
- Min/max stacks: `MinStackUsingSingleStack`, `MinStackUsingTwoStacks`, `GreatestElementConstantTime`, `SmallestElementConstantTime`
- Classics: `LargestRectangle`, `TrappingRainwater`, `StockSpanProblem`, `CelebrityFinder`, `SortStack`, `StackUsingTwoQueues`

## Streaming
- `DynamicTimeWarping` (distance + alignment path, optional Sakoe-Chiba band)
- Filters: `ComplementaryFilter`, `ExponentialMovingAverage`, `HampelFilter`, `MedianFilter`, `KalmanFilter`, `ExtendedKalmanFilter`, `UnscentedKalmanFilter`
- Change/anomaly detection: `Adwin`, `CusumDetector`, `EwmaChangeDetector`, `GeneralizedEsd`
- Online stats: `WelfordAlgorithm`, `P2QuantileEstimator`, `TDigest`
- `ShiftSignal`