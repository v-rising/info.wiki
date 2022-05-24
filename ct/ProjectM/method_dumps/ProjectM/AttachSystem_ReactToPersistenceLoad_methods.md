Type: AttachSystem_ReactToPersistenceLoad


	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystem_ReactToPersistenceLoad
	System.Void OnCreate()
		this._IsPersistenceLoading = True
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/LoadedTag>()
		local2[0] = componentType
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_1822D431E
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._LoadedTagQuery = constant23

		Unity.Entities.World world = base.World

		ProjectM.AttachParentIdSystem existingSystem = world.GetExistingSystem<ProjectM.AttachParentIdSystem>()
		this._AttachParentIdSystem = existingSystem
		throw new System.NullReferenceException()

		INSN_1822D431E:



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystem_ReactToPersistenceLoad
	System.Void OnUpdate()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    base.OnUpdate()
		    ulong local5 = 0

		    base.Enabled = local5
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystem_ReactToPersistenceLoad
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AttachSystem_ReactToPersistenceLoad
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AttachSystemBase.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 constant6 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant5

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant6' (constant value of type System.UInt16)}, local4, local5) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return


