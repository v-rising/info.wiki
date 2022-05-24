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
                goto INSN_182B29527
            endif
		    local7 += local7
		    local7 += 1

		    INSN_182B29527:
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
            goto INSN_182B29B5A
        endif

		if (local2 < local9)
		    local2 += local2
		    local2 += 1
		endif
        
		  = enumerator.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_182B29AC7
        endif
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		enumerator += constant17

		INSN_182B29AC7:
		ulong local12 = 0

		if (enumerator == 0)
            goto INSN_182B29BCC
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_182B29AFC
        endif

		INSN_182B29AFC:
		ulong local14 = 0

		if (enumerator == 0)
            goto INSN_182B29BC4
        endif

		UnityEngine.GameObject gameObject = enumerator.gameObject

		System.Boolean boolean = gameObject.TryGetComponent<ProjectM.Terrain.WorldMapPolygonVertexComponent>(local2) //(T& component)

		if (boolean != False)
		endwhile
        
		goto INSN_182B29BD9
        

		list.Add(local2) //(T item)

		INSN_182B29B5A:

		if (local2 == 0)
            goto INSN_182B29B9B
        endif

		INSN_182B29B9B:

		if (local18 != 0)
            goto INSN_182B29BDF
        endif
		return list
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182B29BC4:

		INSN_182B29BCC:
		throw new System.NullReferenceException()

		INSN_182B29BD9:
		throw new System.NullReferenceException()

		INSN_182B29BDF:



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
            goto INSN_182B29866
        endif

		if (local3 < local9)
		    local3 += local3
		    local3 += 1
		endif
        
		  = enumerator.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_182B29747
        endif
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		enumerator += constant16

		INSN_182B29747:
		ulong local12 = 0

		if (enumerator == 0)
            goto INSN_182B298FD
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_182B2977C
        endif

		INSN_182B2977C:
		ulong local14 = 0

		if (enumerator == 0)
            goto INSN_182B298F5
        endif

		UnityEngine.GameObject gameObject = enumerator.gameObject

		System.Boolean boolean = gameObject.TryGetComponent<ProjectM.Terrain.WorldMapPolygonVertexComponent>(local3) //(T& component)

		if (boolean != False)
		endwhile
        
		goto INSN_182B2990A
        

		UnityEngine.Transform transform2 = local3.transform

		UnityEngine.Vector3 position = .position

		UnityEngine.Transform transform3 = local3.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single = position2.z

		.Add(local3) //(T& value)

		INSN_182B29866:

		if (local3 == 0)
            goto INSN_182B298AA
        endif

		INSN_182B298AA:

		if (local27 != 0)
            goto INSN_182B29910
        endif
		return constant39
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182B298F5:

		INSN_182B298FD:
		throw new System.NullReferenceException()

		INSN_182B2990A:
		throw new System.NullReferenceException()

		INSN_182B29910:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldMapPolygonComponent
	System.Void .ctor()

		base..ctor()
		return


