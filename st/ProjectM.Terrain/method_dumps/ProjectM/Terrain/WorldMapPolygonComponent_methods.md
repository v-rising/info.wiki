Type: WorldMapPolygonComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldMapPolygonComponent
	UnityEngine.Color GetDisplayColor()

		ProjectM.Terrain.IPolygonColorSource[] components = il2cppMethodInfo.GetComponents<ProjectM.Terrain.IPolygonColorSource>()

		System.Boolean boolean = System.Linq.Enumerable.Any<ProjectM.Terrain.IPolygonColorSource>(components) //(IEnumerable`1 source)

		if (boolean != False)
		    System.Func`3<ProjectM.Terrain.IPolygonColorSource,ProjectM.Terrain.IPolygonColorSource,ProjectM.Terrain.IPolygonColorSource> <>9__0_0 = ProjectM.Terrain.WorldMapPolygonComponent/<>c.<>9__0_0

		    if (<>9__0_0 == 0)
		        ProjectM.Terrain.WorldMapPolygonComponent/<>c <>c = ProjectM.Terrain.WorldMapPolygonComponent/<>c.<>9
		        System.Func`3<ProjectM.Terrain.IPolygonColorSource,ProjectM.Terrain.IPolygonColorSource,ProjectM.Terrain.IPolygonColorSource> func = new System.Func`3<ProjectM.Terrain.IPolygonColorSource,ProjectM.Terrain.IPolygonColorSource,ProjectM.Terrain.IPolygonColorSource>()

		        func..ctor(<>c, {'<GetDisplayColor>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        ProjectM.Terrain.WorldMapPolygonComponent/<>c.<>9 = func
		    endif
            

		    ProjectM.Terrain.IPolygonColorSource iPolygonColorSource = System.Linq.Enumerable.Aggregate<ProjectM.Terrain.IPolygonColorSource>(components, <>9__0_0) //(IEnumerable`1 source, Func`3 func)
		    ulong local7 = 0

		    if (local7 >= local8)
                goto INSN_1811F80E7
            endif
		    local7 += local7
		    local7 += 1

		    INSN_1811F80E7:
		      = local7.
		    iPolygonColorSource += iPolygonColorSource
		    local7 += 312
		    local7 += constant35
		      = local7.
		else

		    UnityEngine.Color magenta = UnityEngine.Color.magenta
		endif
        
		this. = constant41
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldMapPolygonComponent
	System.Collections.Generic.List`1<ProjectM.Terrain.WorldMapPolygonVertexComponent> GetVertices()
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.Terrain.WorldMapPolygonVertexComponent> list = new System.Collections.Generic.List`1<ProjectM.Terrain.WorldMapPolygonVertexComponent>()

		list..ctor()

		UnityEngine.Transform transform = base.transform

		System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		if (enumerator == 0)
            goto INSN_1811F871A
        endif

		if (local2 < local9)
		    local2 += local2
		    local2 += 1
		endif
        
		  = enumerator.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_1811F8687
        endif
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		enumerator += constant17

		INSN_1811F8687:
		ulong local12 = 0

		if (enumerator == 0)
            goto INSN_1811F878C
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_1811F86BC
        endif

		INSN_1811F86BC:
		ulong local14 = 0

		if (enumerator == 0)
            goto INSN_1811F8784
        endif

		UnityEngine.GameObject gameObject = enumerator.gameObject

		System.Boolean boolean = gameObject.TryGetComponent<ProjectM.Terrain.WorldMapPolygonVertexComponent>(local2) //(T& component)

		if (boolean != False)
		endwhile
        
		goto INSN_1811F8799
        

		list.Add(local2) //(T item)

		INSN_1811F871A:

		if (local2 == 0)
            goto INSN_1811F875B
        endif

		INSN_1811F875B:

		if (local18 != 0)
            goto INSN_1811F879F
        endif
		return list
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1811F8784:

		INSN_1811F878C:
		throw new System.NullReferenceException()

		INSN_1811F8799:
		throw new System.NullReferenceException()

		INSN_1811F879F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldMapPolygonComponent
	Unity.Collections.NativeList`1<Unity.Mathematics.float2> GetNativePolygon(Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		..ctor()

		UnityEngine.Transform transform = allocator.transform

		System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		if (enumerator == 0)
            goto INSN_1811F8426
        endif

		if (local3 < local9)
		    local3 += local3
		    local3 += 1
		endif
        
		  = enumerator.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_1811F8307
        endif
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		enumerator += constant16

		INSN_1811F8307:
		ulong local12 = 0

		if (enumerator == 0)
            goto INSN_1811F84BD
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_1811F833C
        endif

		INSN_1811F833C:
		ulong local14 = 0

		if (enumerator == 0)
            goto INSN_1811F84B5
        endif

		UnityEngine.GameObject gameObject = enumerator.gameObject

		System.Boolean boolean = gameObject.TryGetComponent<ProjectM.Terrain.WorldMapPolygonVertexComponent>(local3) //(T& component)

		if (boolean != False)
		endwhile
        
		goto INSN_1811F84CA
        

		UnityEngine.Transform transform2 = local3.transform

		UnityEngine.Vector3 position = .position

		UnityEngine.Transform transform3 = local3.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single = position2.z

		.Add(local3) //(T& value)

		INSN_1811F8426:

		if (local3 == 0)
            goto INSN_1811F846A
        endif

		INSN_1811F846A:

		if (local27 != 0)
            goto INSN_1811F84D0
        endif
		return constant39
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1811F84B5:

		INSN_1811F84BD:
		throw new System.NullReferenceException()

		INSN_1811F84CA:
		throw new System.NullReferenceException()

		INSN_1811F84D0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldMapPolygonComponent
	System.Void .ctor()

		base..ctor()
		return


