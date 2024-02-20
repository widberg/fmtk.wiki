# `rand`

[microsoft.com `rand`](https://learn.microsoft.com/en-us/cpp/c-runtime-library/reference/rand?view=msvc-170)  
[cppreference.com `rand`](https://en.cppreference.com/w/c/numeric/random/rand)  
[Understanding the algorithm of Visual C++'s rand() function](https://stackoverflow.com/questions/6793065/understanding-the-algorithm-of-visual-cs-rand-function)  

Observed being called by `WeatherManager_G`.

```cpp
#define RAND_MAX 0x7fff

int rand() {
  _ptiddata ptd = _getptd();
  unsigned int r = 214013 * ptd->_holdrand + 2531011;
  ptd->_holdrand = r;
  return (r >> 16) & RAND_MAX;
}
```

# `Random::ran1()`

[Lehmer random number generator](https://en.wikipedia.org/wiki/Lehmer_random_number_generator)

Gets called way more often than `rand`.

## Constants and Static State

```cpp
static const int    IA    = 16807;
static const int    IM    = 0x7FFFFFFF;
static const int    IQ    = 127773;
static const int    NTAB  = 32;
static const int    NDIV  = (1+(IM-1)/NTAB); // 1+(0x7FFFFFFF-1)/32 = 0x4000000
static const double AM    = (1.0f/IM); // 1.0f/0x7FFFFFFF = 4.6566129e-10
static const double EPS   = 1.2e-7f;
static const double RNMX  = (1.0f-EPS); // 0.99999988

static int idum = 0;
static int m_iY = 0;
static int m_iV[32] = {};
```

## `InitRandomSeed` Command

```cpp
char CallbackInitRandomSeed() {
  if (GlobalCommandManager->argc < 1 || !GlobalCommandManager->valueHasFloat[1])
    return 0;

  idum = (int)GlobalCommandManager->valueAsFloat[1];
  if (idum >= 0)
    idum = -idum;

  Random_Z::ran1();

  return 1;
}
```

## `Random::ran1()`

```cpp
double Random_Z::ran1() {
  if (idum <= 0 || !m_iY) {
    idum = -idum;
    if (idum < 1)
      idum = 1;

    for (int j = NTAB + 7; j >= 0; j--) {
      int k = idum / IQ;
      idum = IA * idum - IM * k;
      if (idum < 0)
        idum += IM;
      if (j < NTAB)
        m_iV[j] = idum;
    }

    m_iY = m_iV[0];
  }

  int k = idum / IQ;
  idum = IA * idum - IM * k;
  if (idum < 0)
    idum += IM;

  int j = m_iY / NDIV;
  m_iY = m_iV[j];
  m_iV[j] = idum;
  
  double temp = AM * m_iY;
  if (temp > RNMX)
    return RNMX;
  return temp;
}
```

# `Random::ran2()`

Usually inlined and rarely used compared to the other random functions.

## Constants and Static State

```cpp
static int idum2 = 0.5;
static int m_iY2 = 2.0;
```

## `Random::ran2()`

```cpp
double Random_Z::ran1() {
  float f = (idum2 * 8.2145452 + m_iY2) * 1.4154547;
  unsigned int r = *(unsigned int*)&f & 0x7FFFFF | 0x3F800000; // 1.X
  idum2 = *(float*)&r - 1.0; // 0.X
  return idum2;
}
```
