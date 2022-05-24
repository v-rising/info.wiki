Type: BehaviourExcludeFilterAttribute


	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourExcludeFilterAttribute
	System.Void .ctor(System.Type[] types)

		base..ctor()
		this.Types = types



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourExcludeFilterAttribute
	System.Void .ctor(System.String[] typesViaReflection)

		base..ctor()
		System.Func`2<System.String,System.Type> <>9__2_0 = ProjectM.BehaviourExcludeFilterAttribute/<>c.<>9__2_0

		if (<>9__2_0 == 0)
		    ProjectM.BehaviourExcludeFilterAttribute/<>c <>c = ProjectM.BehaviourExcludeFilterAttribute/<>c.<>9
		    System.Func`2<System.String,System.Type> func = new System.Func`2<System.String,System.Type>()

		    func..ctor(<>c, {'<.ctor>b__2_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.BehaviourExcludeFilterAttribute/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<System.String> iEnumerable = System.Linq.Enumerable.Select<System.String, System.Type>(typesViaReflection, <>9__2_0) //(IEnumerable`1 source, Func`2 selector)
		System.Func`2<System.Type,System.Boolean> <>9__2_1 = ProjectM.BehaviourExcludeFilterAttribute/<>c.<>9__2_1

		if (<>9__2_1 != 0)
            goto INSN_1827AFD9A
        endif
		ProjectM.BehaviourExcludeFilterAttribute/<>c <>c2 = ProjectM.BehaviourExcludeFilterAttribute/<>c.<>9
		System.Func`2<System.Type,System.Boolean> func2 = new System.Func`2<System.Type,System.Boolean>()

		func2..ctor(<>c2, {'<.ctor>b__2_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.BehaviourExcludeFilterAttribute/<>c.<>9 = func2

		INSN_1827AFD9A:

		System.Collections.Generic.IEnumerable`1<System.Type> iEnumerable2 = System.Linq.Enumerable.Where<System.Type>(iEnumerable, func2) //(IEnumerable`1 source, Func`2 predicate)

		System.Type[] typeArray = System.Linq.Enumerable.ToArray<System.Type>(iEnumerable2) //(IEnumerable`1 source)
		this.Types = typeArray
		throw new System.NullReferenceException()


