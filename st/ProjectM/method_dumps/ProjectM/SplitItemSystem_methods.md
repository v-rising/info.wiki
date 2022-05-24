Type: SplitItemSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SplitItemSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SplitItemEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'FromCharacter' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant22

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SplitItemSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		.Complete()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.SplitItemEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.SplitItemEvent>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		if (local3 < )
		    System.Int32 0 = 0

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		        System.Boolean boolean2 = ProjectM.InventoryUtilitiesServer.SplitItemStacks()
		        local3 += local3

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.EventHelperServer.SendEventResponse()
		    endif
            
		    local3 += 1
		endwhile
        
		goto INSN_1847EDBC6
        
		else
		local3 += 1
		endif
    
		throw new System.MissingMethodException()

		if (local3 != 0)
        goto INSN_1847EDC84
    endif

		if (local3 == 0)
        goto INSN_1847EDC17
    endif
		System.Int32 -1 = 4294967295

		if ( != 194)
        goto INSN_1847EDC17
    endif

		INSN_1847EDC17:
		throw new System.MissingMethodException()

		if (constant40 != 0)
        goto INSN_1847EDC8F
    endif

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		.DestroyEntity()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1847EDC84:

		INSN_1847EDC8F:



	Generated Pseudocode:

	Declaring Type: ProjectM.SplitItemSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SplitItemSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


