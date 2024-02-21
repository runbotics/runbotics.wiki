[Overview](#overview)

[Possibilities](#possibilities)

[Source files](#source)

[Examples](#examples)


## Overview
EnvServices help with calculate value of new variable during initialization. 

## Possibilities
* Old way **$**:

We can choose method from `environment.services.*` and arguments from `environment.variables.*`. For example `${environment.services.getLength(environment.variables.var1)}`.

* New way **#**:

In new way it's possible to call method and argument just by name, so above example will look like `#{getLength(var1)}`.

It's also possible to use method invocation in another method call, for example: `#{getLength(#{increment(var1)})}`

Modeler will suggest all available methods:

![image](https://github.com/runbotics/runbotics/assets/41999745/5fcf3ab9-1fbb-493a-9636-af0577b085e6)


## Source
Implementations of methods are in [CustomServices.ts](https://github.com/runbotics/runbotics/blob/master/runbotics/runbotics-desktop/src/core/bpm/CustomServices.ts).

Suggestions are in [useOptions.ts](https://github.com/runbotics/runbotics/blob/master/runbotics/runbotics-orchestrator-ui/src/src-app/hooks/useOptions.ts).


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

![image](https://github.com/runbotics/runbotics/assets/41999745/9d71090d-4424-4a7d-93c2-ff7822f84e7e)

![image](https://github.com/runbotics/runbotics/assets/41999745/e19c5e81-64c3-42df-ad68-7872f9dada48)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/503bcf4c-db51-44bf-a87b-44fa3d2aac6a)

</details>

<details>
  <summary>jsonAsString(arg)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/0dbde579-205d-4f9f-81d8-9c18da312f0b)

![image](https://github.com/runbotics/runbotics/assets/41999745/23319069-3b62-4a4b-8b48-c6275c12a98a)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/c2ec9cc9-ed4b-4c7c-abf0-517f644896bf)

</details>

<details>
  <summary>isEmptyString(str)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/f176e0a7-62e2-4782-b2ae-cb5cbf088627)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/f5563ba6-8a51-4a1f-ae5b-76c204e6bb8d)

</details>

<details>
  <summary>isEqual(arg1, arg2)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/289a8dc9-6b75-4d48-aa91-f0f49d9e9def)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/f5f8f928-d264-4459-a67a-d53e52af298b)

</details>

<details>
  <summary>isNotEqual(arg1, arg2)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/2a670126-4484-46b3-a043-5549bb6d55d5)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/07b05f1e-b520-4b56-8dc4-b7388965945e)

</details>

<details>
  <summary>isBlank(value)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/3bb5412b-45d3-4e4b-b2e3-e3fb3e4af17a)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/58048fe6-cb53-42e7-86ea-f04177071e80)

</details>

<details>
  <summary>push(array, newElement)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/1c741ec8-6da5-46e2-bc26-cc1d64c7e969)

![image](https://github.com/runbotics/runbotics/assets/41999745/aa15122a-3b63-422e-a2f1-1dd0c0c173c2)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/3648af1d-c057-4a54-9057-05089d0ee7b1)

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

![image](https://github.com/runbotics/runbotics/assets/41999745/ec0cebd9-7440-4707-8259-1d54099d0e7f)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/22ae0cc7-9e0b-4df5-b4dd-21c761518a18)

</details>

<details>
  <summary>splitAndPick(arg1, splitter, pick)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/f37f73aa-86be-4b48-b2e5-5f51db266f3b)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/71bea1c7-9425-4908-8cfe-455626f324e8)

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

* Without format:

![image](https://github.com/runbotics/runbotics/assets/41999745/4eee89ab-5855-4cf6-913e-379da6de9384)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/2a635ea4-7682-4ff5-8b4c-9c0468472e48)

* With format:

![image](https://github.com/runbotics/runbotics/assets/41999745/3850c7e3-114a-4d22-977a-d31f13d7445a)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/cdd3b1ea-3a4c-4301-9663-4506996cec1c)

</details>

<details>
  <summary>getPreviousWorkday()</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/31148038-3c27-4292-90b9-71fa9b3d7598)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/f256a13f-f7d4-4575-a873-c002cfbcaf26)

</details>

<details>
  <summary>getFirstWorkingDayOfCurrentMonth(format?)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/aef8aa65-9df3-4b24-ae39-8a736547b81e)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/c805a881-f694-43eb-8809-62678335e818)

</details>

<details>
  <summary>getFirstWorkingDayOfFutureMonth(monthNumber, format?)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/1835fc70-0d73-49f6-b2ab-8a285dc7f3aa)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/a78ec973-108e-4c5e-98fd-6b739f3442cd)

</details>

<details>
  <summary>getLastWorkingDayOfCurrentMonth(format?)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/df18d15e-7b92-4d67-a2e4-c5934c690169)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/19bfaa5e-1b4d-413b-b705-03bb0dcc5986)

</details>

<details>
  <summary>getLastWorkingDayOfFutureMonth(monthNumber, format?)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/7732f217-ff93-46cb-b144-90c6816d0add)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/b9836ef5-fae4-4c60-aa2c-78df720f533d)

</details>

<details>
  <summary>objFromArray(arr, key?)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/2064094e-52d0-4670-b88d-ecd285fa40fa)

![image](https://github.com/runbotics/runbotics/assets/41999745/af6983a1-abdd-4499-99d1-73687c20535c)

![image](https://github.com/runbotics/runbotics/assets/41999745/59bcc600-06ca-4d34-a221-6cc3160e6431)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/fff99422-02e1-474f-97aa-5495eb60d83c)

</details>

<details>
  <summary>readEnv(key)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/52f02546-ae39-42ac-8ae7-90f4b1fd2fcb)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/f848c62c-0e86-4788-b468-270e86a576a0)

</details>

<details>
  <summary>jsonToPrettyHTML(object)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/1f8ab321-fab5-4490-88de-14a689034608)

![image](https://github.com/runbotics/runbotics/assets/41999745/0d961a5f-fb72-4218-ab9b-f298e0d1e89c)

![image](https://github.com/runbotics/runbotics/assets/41999745/95f3c76b-4240-4a0d-b0da-1f4bb3fcecc8)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/c0d8d30d-9799-4aea-a662-129b756ba65c)

</details>

<details>
  <summary>roundAll(object)</summary>

![image](https://github.com/runbotics/runbotics/assets/41999745/9a5e4f7b-4ce7-469b-b006-bb3e58b8b8a7)

![image](https://github.com/runbotics/runbotics/assets/41999745/29829265-6e48-4867-a816-fffdea146fab)

![image](https://github.com/runbotics/runbotics/assets/41999745/a9af5d56-6105-466b-92b0-5ecdc400ca5f)

Result:

![image](https://github.com/runbotics/runbotics/assets/41999745/2bf41a38-333c-4576-93e0-d30be158a1cd)

</details>
