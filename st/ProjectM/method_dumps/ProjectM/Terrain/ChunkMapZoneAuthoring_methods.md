Type: ChunkMapZoneAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneAuthoring
	UnityEngine.Color GetZoneColor()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    UnityEngine.Color white = UnityEngine.Color.white
		    this. = constant11
		    return this
		endif
        
		  = boolean.
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneAuthoring
	System.Collections.Generic.List`1<ProjectM.Terrain.ChunkMapZoneVertexAuthoring> GetVertices()
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.Terrain.ChunkMapZoneVertexAuthoring> list = new System.Collections.Generic.List`1<ProjectM.Terrain.ChunkMapZoneVertexAuthoring>()

		list..ctor()

		UnityEngine.Transform transform = base.transform

		System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		if (enumerator == 0)
            goto INSN_1849B458A
        endif

		if (local2 < local9)
		    local2 += local2
		    local2 += 1
		endif
        
		  = enumerator.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_1849B44F7
        endif
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		enumerator += constant17

		INSN_1849B44F7:
		ulong local12 = 0

		if (enumerator == 0)
            goto INSN_1849B45FC
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_1849B452C
        endif

		INSN_1849B452C:
		ulong local14 = 0

		if (enumerator == 0)
            goto INSN_1849B45F4
        endif

		UnityEngine.GameObject gameObject = enumerator.gameObject

		System.Boolean boolean = gameObject.TryGetComponent<ProjectM.Terrain.ChunkMapZoneVertexAuthoring>(local2) //(T& component)

		if (boolean != False)
		endwhile
        
		goto INSN_1849B4609
        

		list.Add(local2) //(T item)

		INSN_1849B458A:

		if (local2 == 0)
            goto INSN_1849B45CB
        endif

		INSN_1849B45CB:

		if (local18 != 0)
            goto INSN_1849B460F
        endif
		return list
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849B45F4:

		INSN_1849B45FC:
		throw new System.NullReferenceException()

		INSN_1849B4609:
		throw new System.NullReferenceException()

		INSN_1849B460F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneAuthoring
	Unity.Collections.NativeList`1<Unity.Mathematics.float2> GetNativePolygon(Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		..ctor()

		UnityEngine.Transform transform = allocator.transform

		System.Collections.IEnumerator enumerator = transform.GetEnumerator()

		if (enumerator == 0)
            goto INSN_1849B4296
        endif

		if (local3 < local9)
		    local3 += local3
		    local3 += 1
		endif
        
		  = enumerator.
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_1849B4177
        endif
		 += Transform
		//UNKNOWN CLASS OFFSET READ HERE
		enumerator += constant16

		INSN_1849B4177:
		ulong local12 = 0

		if (enumerator == 0)
            goto INSN_1849B432D
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Transform)
            goto INSN_1849B41AC
        endif

		INSN_1849B41AC:
		ulong local14 = 0

		if (enumerator == 0)
            goto INSN_1849B4325
        endif

		UnityEngine.GameObject gameObject = enumerator.gameObject

		System.Boolean boolean = gameObject.TryGetComponent<ProjectM.Terrain.ChunkMapZoneVertexAuthoring>(local3) //(T& component)

		if (boolean != False)
		endwhile
        
		goto INSN_1849B433A
        

		UnityEngine.Transform transform2 = local3.transform

		UnityEngine.Vector3 position = .position

		UnityEngine.Transform transform3 = local3.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single = position2.z

		.Add(local3) //(T& value)

		INSN_1849B4296:

		if (local3 == 0)
            goto INSN_1849B42DA
        endif

		INSN_1849B42DA:

		if (local27 != 0)
            goto INSN_1849B4340
        endif
		return constant39
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1849B4325:

		INSN_1849B432D:
		throw new System.NullReferenceException()

		INSN_1849B433A:
		throw new System.NullReferenceException()

		INSN_1849B4340:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneAuthoring
	UnityEngine.Color GetEdgeColor()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeList`1<Unity.Mathematics.float2> nativePolygon = .GetNativePolygon()

		System.Int32 length = .Length

		System.Int32 length2 = .Length

		UnityEngine.Color yellow = UnityEngine.Color.yellow

		UnityEngine.Color red = UnityEngine.Color.red

		.Dispose()

		if (constant19 == 0)
		    return constant18
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneAuthoring
	System.Void .ctor()

		base..ctor()
		return


