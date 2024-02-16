[Overview](#overview)

[Possibilites](#possibilities)

[Source files](#source)

[Examples](#examples)


## Overview
EnvServices help with calculate value of new variable during initialization. 

## Possibilites
* Old way **$**:

We can choose method from `environment.services.*` and arguments from `environment.variables.*`. For example `${enironment.services.getLength(envirionment.variables.var1)}`.

* New way **#**:

In new way it's possible to call method and argument just by name, so above example will look like `#{getLength(var1)}`.

It's also possible to use method invocation in another method call, for example: `#{getLength(#{increment(var1)})}`

Modeler will suggest all available methods:

![image](https://github.com/runbotics/runbotics/assets/41999745/5fcf3ab9-1fbb-493a-9636-af0577b085e6)


## Source
Implementations of methods are in [CustomServices.ts](https://github.com/runbotics/runbotics/blob/develop/runbotics/runbotics-desktop/src/core/bpm/CustomServices.ts).

Suggestions are in [useOptions.ts](https://github.com/runbotics/runbotics/blob/develop/runbotics/runbotics-orchestrator-ui/src/src-app/hooks/useOptions.ts).


## Examples
Below are all currently method available to call (with examples from RunBotics app).

<details>
  <summary>slice(value, start, end)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/b33b91d0-e448-4bf7-967c-9b219b95e10b)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/391c3f63-b72e-4de8-80a4-fc0ccd439e85)

</details>

<details>
  <summary>merge(obj1, obj2)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/602305bd-e043-4a58-bf56-900ef273bfb7)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/0528a761-bfb8-46cf-ab70-999b678d70cc)


</details>

<details>
  <summary>negation(arg)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/a1a1c0da-26d4-4f88-af00-06af3bdb836d)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/12d3fcc6-6a7d-4146-8662-b2e83fbafba9)


</details>

<details>
  <summary>decrement(arg)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/184c883b-53c1-45f7-af9e-12af377fe769)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/51ff4308-2c4e-48bb-8fab-e6c3eaecd392)

</details>

<details>
  <summary>increment(arg)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/72a868de-012a-45ff-bc1b-5df6395482ab)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/03273bea-e07d-402d-a821-ac57b3d09d7f)

</details>

<details>
  <summary>getLength(arg)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/c7a3b942-7f87-4226-899f-847ebd2a5ab6)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/a869490f-f1b4-4fd0-853e-9a2a99d2d64f)

</details>

<details>
  <summary>getLastElemIdx(arg)</summary>


</details>

<details>
  <summary>jsonAsString(arg)</summary>


</details>

<details>
  <summary>isEmptyString(str)</summary>


</details>

<details>
  <summary>isEqual(arg1, arg2)</summary>


</details>

<details>
  <summary>isNotEqual(arg1, arg2)</summary>


</details>

<details>
  <summary>isBlank(value)</summary>


</details>

<details>
  <summary>push(array, newElement)</summary>


</details>

<details>
  <summary>concat(arg1, arg2)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/311a7b8d-7d9c-4e5f-b7ac-f392f65cb705)

![image](https://github.com/runbotics/runbotics/assets/41999745/3c05793a-0f69-49ee-ae27-46c3fad291bf)

![image](https://github.com/runbotics/runbotics/assets/41999745/eb5dd5aa-1511-416c-a3cc-47d4ffd8d726)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/0e3da177-86cb-47d5-94d4-564a88ce9d2b)


</details>

<details>
  <summary>split(arg1, splitter)</summary>


</details>

<details>
  <summary>splitAndPick(arg1, splitter, pick)</summary>


</details>

<details>
  <summary>parseJson(json)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/726ec61a-aecc-4c2e-aea3-1ffbf1913890)

![image](https://github.com/runbotics/runbotics/assets/41999745/19e411a9-fe3a-4d8d-a58a-56866c1c7ccd)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/a42f29a3-8550-4c53-bd2f-9bf2fddd90d5)


</details>

<details>
  <summary>getCurrentDate(format?)</summary>


</details>

<details>
  <summary>getPreviousWorkday()</summary>


</details>

<details>
  <summary>getFirstWorkingDayOfCurrentMonth(format?)</summary>


</details>

<details>
  <summary>getFirstWorkingDayOfFutureMonth(monthNumber, format?)</summary>


</details>

<details>
  <summary>getLastWorkingDayOfCurrentMonth(format?)</summary>


</details>

<details>
  <summary>getLastWorkingDayOfFutureMonth(monthNumber, format?)</summary>


</details>

<details>
  <summary>objFromArray(arr, key?)</summary>


</details>

<details>
  <summary>readEnv(key)</summary>


</details>

<details>
  <summary>jsonToPrettyHTML(object)</summary>


</details>

<details>
  <summary>roundAll(object)</summary>


</details>
