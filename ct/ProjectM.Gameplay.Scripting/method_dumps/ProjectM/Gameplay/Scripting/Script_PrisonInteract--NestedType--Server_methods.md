Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PrisonInteract/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_PrisonInteract_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_PrisonInteract_DataServer>()
		ProjectM.PrefabGUID imprisonedBuff = component.ImprisonedBuff

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.EntityCreator component2 = game.GetComponent<ProjectM.EntityCreator>()
		  = component2.

		Unity.Entities.Entity syncedEntityOrNull = game.GetSyncedEntityOrNull()
		ulong local10 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (syncedEntityOrNull == 0)

		    ProjectM.PrisonCell component3 = syncedEntityOrNull.GetComponent<ProjectM.PrisonCell>()
		    ulong local14 = 0

		    game.SetComponentImmediate<ProjectM.PrisonCell>()

		    if (local14 != 0)

		        System.Int32 length = game.Length

		        if (length != 0)

		            T item = game.Item
		              = .
		        else
		            ulong local18 = 0
		            ulong local19 = 0
		        endif
                

		        Unity.Entities.Entity syncedEntityOrNull2 = game.GetSyncedEntityOrNull()
		        ulong local22 = 0

		        [instruction error - managed method being called is null]

		        if (local19 != 0)
                    goto INSN_18378D855
                endif

		        [instruction error - managed method being called is null]

		        if (syncedEntityOrNull2 != 0)
                    goto INSN_18378D9A0
                endif

		        Unity.Entities.Entity syncedEntityOrNull3 = syncedEntityOrNull2.GetSyncedEntityOrNull()

		        game.RemoveComponent<ProjectM.Imprisoned>(syncedEntityOrNull3) //(Entity entity)

		        ProjectM.Mountable component4 = game.GetComponent<ProjectM.PrisonCell>(local18) //(Entity entity)

		        Unity.Entities.Entity syncedEntityOrNull4 = game.GetSyncedEntityOrNull()
		        ulong local29 = 0

		        System.Boolean boolean = game.TryInstantiateBuffEntityImmediate(owner, syncedEntityOrNull4, local18, local29) //(Entity creator, Entity target, PrefabGUID prefabGuid, OnSpawnedDelegate callback)

		        if (boolean == False)
                    goto INSN_18378D9A0
                endif
		        ulong local31 = 0

		        [instruction error - managed method being called is null]
		        ulong local32 = 0

		        [instruction error - managed method being called is null]
		          = boolean.

		        game.SetComponentImmediate<ProjectM.PrisonCell>(syncedEntityOrNull, local32) //(Entity entity, T component)

		        INSN_18378D855:

		        [instruction error - managed method being called is null]

		        if (boolean != False)
                    goto INSN_18378D9A0
                endif
		        ulong local34 = 0

		        [instruction error - managed method being called is null]
		          = boolean.

		        game.SetComponentImmediate<ProjectM.PrisonCell>(syncedEntityOrNull, local34) //(Entity entity, T component)

		        game.AddComponentData<ProjectM.Imprisoned>()

		        Unity.Transforms.Translation component5 = game.GetComponent<Unity.Transforms.Translation>()

		        ProjectM.Mountable component6 = game.GetComponent<Unity.Transforms.Translation>()
		        ulong local37 = 0

		        System.Boolean boolean2 = game.TryGetBuff()

		        if (boolean2 == False)
                    goto INSN_18378D954
                endif

		        game.Destroy()

		        INSN_18378D954:
		        System.Int32 local40 = imprisonedBuff.GuidHash

		        System.Boolean boolean3 = game.TryInstantiateBuffEntityImmediate()

		        if (boolean3 == False)
                    goto INSN_18378D9A0
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.FollowerBuffer> buffer = game.GetBuffer<ProjectM.FollowerBuffer>()

		        game.Clear()

		        INSN_18378D9A0:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PrisonInteract/Server
	static ProjectM.PrefabGUID GetCharmBuffPrefabGuid(ProjectM.Scripting.ServerGameManager& game, ProjectM.Gameplay.Scripting.Script_PrisonInteract_DataServer& dataServer, Unity.Entities.Entity entity)

		System.Boolean boolean = game.HasComponent<ProjectM.Mountable>(entity) //(Entity entity)

		if (boolean != False)
		    return constant6
		endif
        
		ProjectM.PrefabGUID charmBuffHuman = dataServer.CharmBuffHuman
		return charmBuffHuman



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PrisonInteract/Server
	static System.Boolean TryGetFollower(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity entity, Unity.Entities.Entity& follower)
		ulong local3 = 0

		System.Boolean boolean = game.TryGetBuffer<ProjectM.FollowerBuffer>(entity, local3) //(Entity entity, DynamicBuffer`1& output)

		if (boolean != False)

		    System.Int32 length = .Length

		    if (length != 0)

		        T item = .Item
		          = .
		        follower.Index = 0
		        return True
		    endif
            
		    ulong local8 = 0
		    follower.Index = local8
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_PrisonInteract/Server
	System.Void .ctor()

		base..ctor()
		return


