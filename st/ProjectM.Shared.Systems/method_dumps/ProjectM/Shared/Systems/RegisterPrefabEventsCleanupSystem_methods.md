Type: RegisterPrefabEventsCleanupSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RegisterPrefabEventsCleanupSystem
	System.Void OnCreate()
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'RegisterPrefabEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local2[0] = componentType
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(27, local2) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_180F9D2D8
            endif
		endif
        
		local1[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._RegisterEventQuery = constant30
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'RegisterPrefabInheritance' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local11[0] = componentType2
		System.Int32 27 = 27

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(27, local11) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_180F9D221
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_180F9D308
        endif

		INSN_180F9D221:
		local10[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._RegisterInheritanceQuery = constant46
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'NewPrefabsRegisteredEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local19[0] = componentType3

		[instruction error - managed method being called is null]
		this._NewPrefabsRegisteredQuery = constant54
		return
		throw new System.NullReferenceException()

		INSN_180F9D2D8:

		INSN_180F9D308:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RegisterPrefabEventsCleanupSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<ProjectM.NewPrefabsRegisteredEvent> nativeArray = .ToComponentDataArray<ProjectM.NewPrefabsRegisteredEvent>()

		    if (local2 > 0)
		        System.Boolean local9 = local2 != 0

		        if (local2 == 0)
		        endif
                

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        Unity.Entities.EntityQuery _NewPrefabsRegisteredQuery = this._NewPrefabsRegisteredQuery

		        .DestroyEntity(_NewPrefabsRegisteredQuery) //(EntityQuery entityQuery)
		        throw new System.MissingMethodException()

		        if (_NewPrefabsRegisteredQuery != 0)
                    goto INSN_180F9D4FF
                endif
		    endif
            

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    Unity.Entities.EntityQuery _RegisterInheritanceQuery = this._RegisterInheritanceQuery

		    .DestroyEntity(_RegisterInheritanceQuery) //(EntityQuery entityQuery)

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
                goto INSN_180F9D4D9
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.EntityQuery _RegisterEventQuery = this._RegisterEventQuery

		    .DestroyEntity(_RegisterEventQuery) //(EntityQuery entityQuery)

		    INSN_180F9D4D9:

		    if (local4 == 0)
                goto INSN_180F9D4F1
            endif

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    ProjectM.NewPrefabsRegisteredEvent.SpawnFromConversionGroup(entityManager4) //(EntityManager entityManager)

		    INSN_180F9D4F1:
		    return

		    INSN_180F9D4FF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RegisterPrefabEventsCleanupSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RegisterPrefabEventsCleanupSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


