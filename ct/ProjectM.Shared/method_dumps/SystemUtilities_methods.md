Type: SystemUtilities


	Generated Pseudocode:

	Declaring Type: SystemUtilities
	static Unity.Entities.EntityQueryDesc CreateEntityQueryDesc(Unity.Entities.EntityQueryOptions options, Unity.Entities.ComponentType[] componentTypes)
		System.Int32 local2 = options.value__
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		System.Func`2<Unity.Entities.ComponentType,System.Boolean> <>9__0_0 = SystemUtilities/<>c.<>9__0_0

		if (<>9__0_0 == 0)
		    SystemUtilities/<>c <>c = SystemUtilities/<>c.<>9
		    System.Func`2<Unity.Entities.ComponentType,System.Boolean> func = new System.Func`2<Unity.Entities.ComponentType,System.Boolean>()

		    func..ctor(<>c, {'<CreateEntityQueryDesc>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    SystemUtilities/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<Unity.Entities.ComponentType> iEnumerable = System.Linq.Enumerable.Where<Unity.Entities.ComponentType>(componentTypes, <>9__0_0) //(IEnumerable`1 source, Func`2 predicate)

		Unity.Entities.ComponentType[] componentTypeArray = System.Linq.Enumerable.ToArray<Unity.Entities.ComponentType>(iEnumerable) //(IEnumerable`1 source)
		entityQueryDesc.All = componentTypeArray
		System.Func`2<Unity.Entities.ComponentType,System.Boolean> <>9__0_1 = SystemUtilities/<>c.<>9__0_1

		if (<>9__0_1 != 0)
            goto INSN_183701208
        endif
		SystemUtilities/<>c <>c2 = SystemUtilities/<>c.<>9
		System.Func`2<Unity.Entities.ComponentType,System.Boolean> func2 = new System.Func`2<Unity.Entities.ComponentType,System.Boolean>()

		func2..ctor(<>c2, {'<CreateEntityQueryDesc>b__0_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		SystemUtilities/<>c.<>9 = func2

		INSN_183701208:

		System.Collections.Generic.IEnumerable`1<Unity.Entities.ComponentType> iEnumerable2 = System.Linq.Enumerable.Where<Unity.Entities.ComponentType>(componentTypes, func2) //(IEnumerable`1 source, Func`2 predicate)
		System.Func`2<Unity.Entities.ComponentType,Unity.Entities.ComponentType> <>9__0_2 = SystemUtilities/<>c.<>9__0_2

		if (<>9__0_2 != 0)
            goto INSN_1837012C4
        endif
		SystemUtilities/<>c <>c3 = SystemUtilities/<>c.<>9
		System.Func`2<Unity.Entities.ComponentType,Unity.Entities.ComponentType> func3 = new System.Func`2<Unity.Entities.ComponentType,Unity.Entities.ComponentType>()

		func3..ctor(<>c3, {'<CreateEntityQueryDesc>b__0_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		SystemUtilities/<>c.<>9 = func3

		INSN_1837012C4:

		System.Collections.Generic.IEnumerable`1<Unity.Entities.ComponentType> iEnumerable3 = System.Linq.Enumerable.Select<Unity.Entities.ComponentType, Unity.Entities.ComponentType>(iEnumerable2, func3) //(IEnumerable`1 source, Func`2 selector)

		Unity.Entities.ComponentType[] componentTypeArray2 = System.Linq.Enumerable.ToArray<Unity.Entities.ComponentType>(iEnumerable3) //(IEnumerable`1 source)
		entityQueryDesc.None = componentTypeArray2
		entityQueryDesc.Options = local2
		return entityQueryDesc
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SystemUtilities
	static Unity.Entities.EntityQueryDesc CreateEntityQueryDescWithAny(Unity.Entities.EntityQueryOptions options, Unity.Entities.ComponentType[] any, Unity.Entities.ComponentType[] componentTypes)
		System.Int32 local3 = options.value__
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		System.Func`2<Unity.Entities.ComponentType,System.Boolean> <>9__1_0 = SystemUtilities/<>c.<>9__1_0

		if (<>9__1_0 == 0)
		    SystemUtilities/<>c <>c = SystemUtilities/<>c.<>9
		    System.Func`2<Unity.Entities.ComponentType,System.Boolean> func = new System.Func`2<Unity.Entities.ComponentType,System.Boolean>()

		    func..ctor(<>c, {'<CreateEntityQueryDescWithAny>b__1_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 32
		    SystemUtilities/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<Unity.Entities.ComponentType> iEnumerable = System.Linq.Enumerable.Where<Unity.Entities.ComponentType>(componentTypes, <>9__1_0) //(IEnumerable`1 source, Func`2 predicate)

		Unity.Entities.ComponentType[] componentTypeArray = System.Linq.Enumerable.ToArray<Unity.Entities.ComponentType>(iEnumerable) //(IEnumerable`1 source)
		entityQueryDesc.All = componentTypeArray
		entityQueryDesc.Any = any
		System.Func`2<Unity.Entities.ComponentType,System.Boolean> <>9__1_1 = SystemUtilities/<>c.<>9__1_1

		if (<>9__1_1 != 0)
            goto INSN_183700E98
        endif
		SystemUtilities/<>c <>c2 = SystemUtilities/<>c.<>9
		System.Func`2<Unity.Entities.ComponentType,System.Boolean> func2 = new System.Func`2<Unity.Entities.ComponentType,System.Boolean>()

		func2..ctor(<>c2, {'<CreateEntityQueryDescWithAny>b__1_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 40
		SystemUtilities/<>c.<>9 = func2

		INSN_183700E98:

		System.Collections.Generic.IEnumerable`1<Unity.Entities.ComponentType> iEnumerable2 = System.Linq.Enumerable.Where<Unity.Entities.ComponentType>(componentTypes, func2) //(IEnumerable`1 source, Func`2 predicate)
		System.Func`2<Unity.Entities.ComponentType,Unity.Entities.ComponentType> <>9__1_2 = SystemUtilities/<>c.<>9__1_2

		if (<>9__1_2 != 0)
            goto INSN_183700F54
        endif
		SystemUtilities/<>c <>c3 = SystemUtilities/<>c.<>9
		System.Func`2<Unity.Entities.ComponentType,Unity.Entities.ComponentType> func3 = new System.Func`2<Unity.Entities.ComponentType,Unity.Entities.ComponentType>()

		func3..ctor(<>c3, {'<CreateEntityQueryDescWithAny>b__1_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 48
		SystemUtilities/<>c.<>9 = func3

		INSN_183700F54:

		System.Collections.Generic.IEnumerable`1<Unity.Entities.ComponentType> iEnumerable3 = System.Linq.Enumerable.Select<Unity.Entities.ComponentType, Unity.Entities.ComponentType>(iEnumerable2, func3) //(IEnumerable`1 source, Func`2 selector)

		Unity.Entities.ComponentType[] componentTypeArray2 = System.Linq.Enumerable.ToArray<Unity.Entities.ComponentType>(iEnumerable3) //(IEnumerable`1 source)
		entityQueryDesc.None = componentTypeArray2
		entityQueryDesc.Options = local3
		return entityQueryDesc
		throw new System.NullReferenceException()


