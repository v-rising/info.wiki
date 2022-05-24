Type: ChunkMapZoneConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneConversionSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ChunkMapZoneAuthoring' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._MapZoneQuery = constant17

		base.OnCreate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneConversionSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local4 = 0
		ulong local5 = 0
		Unity.Entities.EntityQuery _MapZoneQuery = this._MapZoneQuery

		ProjectM.Terrain.ChunkMapZoneAuthoring[] chunkMapZoneAuthoringArray = Unity.Entities.EntityQueryExtensionsForComponentArray.ToComponentArray<ProjectM.Terrain.ChunkMapZoneAuthoring>(_MapZoneQuery) //(EntityQuery group)

		if (chunkMapZoneAuthoringArray.Length != local5)
		    System.Int32 3 = 3

		    Stunlock.Network.NetBufferOut netBufferOut = ProjectM.Terrain.MapZoneSerialization.SerializeArray()
		    Unity.Collections.NativeList`1<System.Byte> m_sourceList = netBufferOut.m_sourceList

		    System.Int32 lengthBytes = .LengthBytes
		    ulong local14 = 0

		    System.Int32 maxPackSizeBytes = ProjectM.Terrain.MapZoneDataPacked.MaxPackSizeBytes

		    System.Int32 lengthBytes2 = .LengthBytes

		    if (lengthBytes2 > 0)

		        .Add()
		        local5 += 1
		        System.Int32 1 = 1

		        System.Int32 lengthBytes3 = .LengthBytes
		    endif
            
		    throw new System.MissingMethodException()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    Unity.Entities.Entity sceneSectionEntity = base.GetSceneSectionEntity()

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager
		    throw new System.MissingMethodException()

		    if (constant45 != 0)
                goto INSN_1849B4AB1
            endif

		    UnityEngine.Debug.LogError("Too many/complex MapZones! Check the MapZone tab or scene content tests for more info.") //(Object message)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1849B4AB1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ChunkMapZoneConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


