## `enum NetworkQuality`
* [`BAD`](#bad)
* [`POOR`](#poor)
* [`FAIR`](#fair)
* [`GOOD`](#good)
* [`EXCELLENT`](#excellent)
* [`getScore(): Int`](#getScore)
* [`getName(): String`](#getName)
\
\
<a name="bad"></a>
### `BAD`

#### Description
The lowest value network quality can have. The score value of this enum member is 1.
\
\
<a name="poor"></a>
### `POOR`

#### Description
The score value of this enum member is 2.
\
\
<a name="fair"></a>
### `FAIR`

#### Description
The score value of this enum member is 3.
\
\
<a name="good"></a>
### `GOOD`

#### Description
The score value of this enum member is 4.
\
\
<a name="excellent"></a>
### `EXCELLENT`

#### Description
The highest value network quality can have. The score value of this enum member is 5.
\
\
<a name="getScore"></a>
### `getScore()`

#### Description
Get the score value for the certain enum member

### Arguments
none

### Returns
[`Int`](https://developer.apple.com/documentation/swift/int) - Score value from 1 to 5 depending on the enum value

### Example
```
var networkQuality: NetworkQuality = .GOOD;
os_log("Network quality score: %@", networkQuality.getScore());
```
\
\
<a name="getName"></a>
## `getName()`

### Description
Returns name of enum member as [`String`](https://developer.apple.com/documentation/swift/string) with possible values:
* EXCELLENT
* GOOD
* FAIR
* POOR
* BAD

### Arguments
none

### Returns
[`String`](https://developer.apple.com/documentation/swift/string) - Enum member name

### Example
```
var networkQuality: NetworkQuality = .FAIR;
os_log("Network quality name: %@", networkQuality.getName());
```