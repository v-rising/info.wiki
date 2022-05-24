Type: ColliderLayerNames


	Generated Pseudocode:

	Declaring Type: ProjectM.ColliderLayerNames
	static System.String[] get_DefaultOptions()
		  = .

		if (ColliderLayerNames == 0)
		    ulong local1 = 0

		    System.Collections.Generic.IEnumerable`1<System.Int32> iEnumerable = System.Linq.Enumerable.Range(local1, null) //(Int32 start, Int32 count)
		    System.Func`2<System.Int32,System.String> <>9__5_0 = ProjectM.ColliderLayerNames/<>c.<>9__5_0

		    if (<>9__5_0 == 0)
		        ProjectM.ColliderLayerNames/<>c <>c = ProjectM.ColliderLayerNames/<>c.<>9
		        System.Func`2<System.Int32,System.String> func = new System.Func`2<System.Int32,System.String>()

		        func..ctor(<>c, {'<get_DefaultOptions>b__5_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        ProjectM.ColliderLayerNames/<>c.<>9 = func
		    endif
            

		    System.Collections.Generic.IEnumerable`1<System.Int32> iEnumerable2 = System.Linq.Enumerable.Select<System.Int32, System.String>(iEnumerable, <>9__5_0) //(IEnumerable`1 source, Func`2 selector)

		    System.String[] stringArray = System.Linq.Enumerable.ToArray<System.String>(iEnumerable2) //(IEnumerable`1 source)
		    . = stringArray
		endif
        
		return ColliderLayerNames



	Generated Pseudocode:

	Declaring Type: ProjectM.ColliderLayerNames
	static System.String[] LoadOptions()
		  = .

		if (ColliderLayerNames == 0)
		    ulong local1 = 0

		    System.Collections.Generic.IEnumerable`1<System.Int32> iEnumerable = System.Linq.Enumerable.Range(local1, null) //(Int32 start, Int32 count)
		    System.Func`2<System.Int32,System.String> <>9__5_0 = ProjectM.ColliderLayerNames/<>c.<>9__5_0

		    if (<>9__5_0 == 0)
		        ProjectM.ColliderLayerNames/<>c <>c = ProjectM.ColliderLayerNames/<>c.<>9
		        System.Func`2<System.Int32,System.String> func = new System.Func`2<System.Int32,System.String>()

		        func..ctor(<>c, {'<get_DefaultOptions>b__5_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        ProjectM.ColliderLayerNames/<>c.<>9 = func
		    endif
            

		    System.Collections.Generic.IEnumerable`1<System.Int32> iEnumerable2 = System.Linq.Enumerable.Select<System.Int32, System.String>(iEnumerable, <>9__5_0) //(IEnumerable`1 source, Func`2 selector)

		    System.String[] stringArray = System.Linq.Enumerable.ToArray<System.String>(iEnumerable2) //(IEnumerable`1 source)
		    . = stringArray
		endif
        
		return ColliderLayerNames


