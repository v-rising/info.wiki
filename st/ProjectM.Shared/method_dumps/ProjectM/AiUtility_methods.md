Type: AiUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static System.Boolean IsNpcsEnabled(SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> serverDebugSettings)

		System.Boolean boolean = serverDebugSettings.HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		    System.Boolean local3 = singleton == 0
		    return local3
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static System.Boolean IsNpcsEnabled(Unity.Entities.EntityManager entityManager)
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SyncedServerDebugSettings' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local4[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		System.Int32 int32 = .CalculateEntityCount()

		if (int32 != 0)

		    ProjectM.SyncedServerDebugSettings singleton = .GetSingleton<ProjectM.SyncedServerDebugSettings>()
		    System.Boolean local15 = singleton == 0
		else
		endif
        

		.Dispose()

		if (constant26 != 0)
            goto INSN_180FB0E82
        endif
		return local16
		throw new System.NullReferenceException()

		INSN_180FB0E82:



	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static System.Void SetAiDebugEnabled(Unity.Entities.ComponentSystemBase system, System.Boolean enableAiDebug)

		System.Boolean boolean = system.HasSingleton<ProjectM.AiDebugEnabled>()

		if (boolean != enableAiDebug)

		    Unity.Entities.EntityManager entityManager = system.EntityManager

		    if (enableAiDebug != False)
                goto INSN_180FB0FD0
            endif

		    Unity.Entities.Entity singletonEntity = system.GetSingletonEntity<ProjectM.AiDebugEnabled>()

		    .DestroyEntity(singletonEntity) //(Entity entity)
		endif
        
		return

		INSN_180FB0FD0:
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'AiDebugEnabled' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local8[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local8) //(ComponentType[] types)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static System.Boolean TryGetTargetPositionFromNetworkedEntity(ProjectM.NetworkedEntity entity, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation, Unity.Mathematics.float2& targetPosition)

		System.Boolean boolean = entity.TryGetSyncedEntity()

		if (boolean != False)

		    System.Boolean boolean2 = getTranslation.HasComponent()

		    if (boolean2 != False)

		        T item = .Item
		          = .
		        return True
		    endif
            
		    ulong local8 = 0
		    targetPosition.x = local8
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static System.Void SetAimInputs(Unity.Mathematics.float2 position, Unity.Mathematics.float2 targetPosition, System.Single y, ProjectM.EntityInput& entityInput)

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		System.Single single = float3.z

		entityInput.SetAllAimPositions()

		if (1 != 0)
		    entityInput.AimDirection.z = local10
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static Unity.Mathematics.float3 GetAimDirection(Unity.Mathematics.float2 position, Unity.Mathematics.float2 targetPosition, System.Single y)
		position.y = 
		position.x = 0
		position. = 0
		return position



	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static System.Boolean IsCooldownsDisabled(SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> serverDebugSettings)

		System.Boolean boolean = serverDebugSettings.HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		    return constant9
		endif
        
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static System.Double GetServerTime(SingletonAccessor`1<ProjectM.ServerTime> accessor)

		System.Boolean boolean = accessor.HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		    return constant9
		endif
        
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static ProjectM.TimeOfDay GetTimeOfDay(SingletonAccessor`1<ProjectM.DayNightCycle> accessor)

		System.Boolean boolean = accessor.HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    ProjectM.TimeOfDay timeOfDay = .TimeOfDay
		    return timeOfDay
		endif
        
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static System.Int32 GetMinionCount(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager)
		ulong local2 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetBuffer<ProjectM.MinionBuffer>()

		if (boolean != False)
		    ulong local4 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.MinionBuffer item = .Item

		        System.Boolean boolean2 = .HasComponent<ProjectM.Minion>()

		        if (boolean2 != False)

		            ProjectM.Minion componentData = .GetComponentData<ProjectM.Minion>()

		            if (componentData != 0)
		                local4 += 1
		            endif
                    
		            local4 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        return local4
		    endif
            
		    ulong local11 = 0
		    return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.AiUtility
	static System.Int32 GetMaxMinions(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager)
		ulong local3 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.MinionMaster>()

		System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.MaxMinionsPerPlayerElement>()

		if (boolean2 != False)

		    System.Int32 length = entityManager.Length

		    if (length > 0)

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetBuffer<ProjectM.AggroBuffer>()

		        if (boolean3 != False)

		            System.Int32 length2 = entityManager.Length

		            if (length2 > 0)

		                T item = entityManager.Item
		                  = .

		                System.Boolean boolean4 = entityManager.HasComponent<ProjectM.PlayerCharacter>()

		                if (boolean4 != False)
		                    local3 += 1
		                endif
                        
		                local3 += 1

		                System.Int32 length3 = entityManager.Length

		                if (local3 <= 0)
                            goto INSN_180FB09A4
                        endif

		                System.Int32 length4 = entityManager.Length
		                System.Int32 -1 = 4294967295

		                ProjectM.MaxMinionsPerPlayerElement item2 = entityManager.Item
		            else
		            endif
                    
		            return 0x7FFFFFFF


