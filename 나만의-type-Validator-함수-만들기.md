express에서 http통신간에 원하는 값이 제대로 들어왔는지 확인  하기 위해 만들었다.

```tsx
// enum으로 내가 지정해놓은 값만 적을 수 있게 함.
export enum ValidateType {
  Number = 'number',
  String = 'string',
  Object = 'object',
  Array = 'array',
  Boolean = 'boolean',
  Undefined = 'undefined',
  Null = 'null',
}

// target이 type에 맞는지 확인하고, callback이 있다면 callback에 들어 맞는지도 확인
export const isValidateType = (target: any, type: ValidateType, callback?: (target:any) => boolean) => {
  if (type === ValidateType.Null && target !== null) {
    return false;
  }

  if (type === ValidateType.Number && !Number.isFinite(Number(target))) {
    return false;
  }

  if (type === ValidateType.Array && !Number.isFinite(target.length)) return false;

  if (
    (type === ValidateType.Object ||
      type === ValidateType.String ||
      type === ValidateType.Boolean ||
      type === ValidateType.Undefined) &&
    typeof target !== type
  )
    return false;

 if(callback && !callback(target)) return false;

  return true;
};

console.log(isValidateType({test: 1, index: 2}, ValidateType.Object,  (target) => {
    if(target.test && target.index && target.aa) return true;
    return false;
}));
```