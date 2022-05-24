Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent/<>c
	static System.Void .cctor()
		ProjectM.Hybrid.UseHybridModelComponent/<>c enumeratorInstance = new ProjectM.Hybrid.UseHybridModelComponent/<>c()

		enumeratorInstance..ctor()
		ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent/<>c
	System.Boolean <Convert>b__5_0(ProjectM.Hybrid.HybridModelTransformComponent x)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(x, local3) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        

		ProjectM.Hybrid.IHybridComponent[] components = x.GetComponents<ProjectM.Hybrid.IHybridComponent>()
		System.Func`2<ProjectM.Hybrid.IHybridComponent,System.Boolean> <>9__5_1 = ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9__5_1

		if (<>9__5_1 != 0)
            goto INSN_1827FD15E
        endif
		ProjectM.Hybrid.UseHybridModelComponent/<>c <>c = ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9
		System.Func`2<ProjectM.Hybrid.IHybridComponent,System.Boolean> func = new System.Func`2<ProjectM.Hybrid.IHybridComponent,System.Boolean>()

		func..ctor(<>c, {'<Convert>b__5_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9 = func

		INSN_1827FD15E:

		System.Boolean boolean2 = System.Linq.Enumerable.Any<ProjectM.Hybrid.IHybridComponent>(components, func) //(IEnumerable`1 source, Func`2 predicate)
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent/<>c
	System.Boolean <Convert>b__5_1(ProjectM.Hybrid.IHybridComponent c)
		ulong local2 = 0
		return local2

		System.Type type = c.GetType()

		System.String name = type.Name

		System.Boolean boolean = System.String.Equals(name, "HybridRagdollComponent") //(String a, String b)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent/<>c
	System.Boolean <GetRequiredNetworked>b__6_0(ProjectM.Hybrid.HybridModelTransformComponent x)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(x, local3) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        

		ProjectM.Hybrid.IHybridComponent[] components = x.GetComponents<ProjectM.Hybrid.IHybridComponent>()
		System.Func`2<ProjectM.Hybrid.IHybridComponent,System.Boolean> <>9__6_1 = ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9__6_1

		if (<>9__6_1 != 0)
            goto INSN_1827FD39E
        endif
		ProjectM.Hybrid.UseHybridModelComponent/<>c <>c = ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9
		System.Func`2<ProjectM.Hybrid.IHybridComponent,System.Boolean> func = new System.Func`2<ProjectM.Hybrid.IHybridComponent,System.Boolean>()

		func..ctor(<>c, {'<GetRequiredNetworked>b__6_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9 = func

		INSN_1827FD39E:

		System.Boolean boolean2 = System.Linq.Enumerable.Any<ProjectM.Hybrid.IHybridComponent>(components, func) //(IEnumerable`1 source, Func`2 predicate)
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent/<>c
	System.Boolean <GetRequiredNetworked>b__6_1(ProjectM.Hybrid.IHybridComponent c)
		ulong local2 = 0
		return local2

		System.Type type = c.GetType()

		System.String name = type.Name

		System.Boolean boolean = System.String.Equals(name, "HybridRagdollComponent") //(String a, String b)
		return boolean
		throw new System.NullReferenceException()


