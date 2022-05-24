Type: AiMoveComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		System.Single targetGoalDistance = this.TargetGoalDistance
		ProjectM.CurveReference circleCurveInRange = this.CircleCurveInRange
		ulong local11 = 0

		if (targetGoalDistance <= local11)
		    targetGoalDistance = local12
		    System.Single local13 = targetGoalDistance * 0.5
		endif
        
		System.Single targetGoalDistanceOuter = this.TargetGoalDistanceOuter

		if (targetGoalDistanceOuter > local11)
            goto INSN_18268D426
        endif
		targetGoalDistanceOuter = targetGoalDistance

		INSN_18268D426:

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()
		local12 = targetGoalDistance

		ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.ModifiableFloat.Create()
		local12 = targetGoalDistanceOuter

		ProjectM.ModifiableFloat modifiableFloat3 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableFloat modifiableFloat4 = ProjectM.ModifiableFloat.Create()

		ProjectM.ModifiableInt modifiableInt = ProjectM.ModifiableInt.Create()

		System.Boolean boolean = .AddComponent<ProjectM.AiMove_Shared>(entity) //(Entity entity)

		System.Boolean boolean2 = .AddComponentData<ProjectM.AiMove_Server>()

		System.Boolean boolean3 = .AddComponentData<ProjectM.GenericCombatMovementData>(entity, local5) //(Entity entity, T componentData)

		System.Boolean boolean4 = .AddComponentData<ProjectM.AiPrioritization_Data>()

		System.Boolean boolean5 = .AddComponent<ProjectM.AiPrioritization_State>(entity) //(Entity entity)

		this.AddMiscAiGameplayData()

		ProjectM.UnitLevelComponent component = base.GetComponent<ProjectM.UnitLevelComponent>()
		ulong local36 = 0

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality(component, local36) //(Object x, Object y)

		if (boolean6 == False)
            goto INSN_18268D74E
        endif

		System.Boolean boolean7 = base.TryGetComponent<ProjectM.UnitStatsComponent>(local36) //(T& component)

		if (boolean7 == False)
            goto INSN_18268D74E
        endif

		System.Boolean boolean8 = base.TryGetComponent<ProjectM.HealthComponent>(local36) //(T& component)

		if (boolean8 == False)
            goto INSN_18268D74E
        endif
		ProjectM.AiMovePattern movePattern = this.MovePattern
		  = movePattern.
		System.Single circleChangeDirectionFrequencyMax = this.CircleChangeDirectionFrequencyMax

		ProjectM.PrefabGUID prefabGUID = ProjectM.AiMoveComponent.<Convert>g__GetSettingsPrefabGuid|11_0()
		  = circleChangeDirectionFrequencyMax.

		ProjectM.PrefabGUID prefabGUID2 = ProjectM.AiMoveComponent.<Convert>g__GetSettingsPrefabGuid|11_0()
		  = circleChangeDirectionFrequencyMax.

		ProjectM.PrefabGUID prefabGUID3 = ProjectM.AiMoveComponent.<Convert>g__GetSettingsPrefabGuid|11_0()
		  = prefabGUID3.
		  = prefabGUID3.
		  = prefabGUID3.
		  = prefabGUID3.

		System.Boolean boolean9 = circleChangeDirectionFrequencyMax.AddComponentData<ProjectM.MinionSpawnData>()

		INSN_18268D74E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveComponent
	System.Boolean ShouldAlertAllies()

		ProjectM.BehaviourTreeBindingAuthoring component = base.GetComponent<ProjectM.BehaviourTreeBindingAuthoring>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Behaviours.BehaviourTreeComponent behaviourTree = component.BehaviourTree

		    if (behaviourTree != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == VillagerBehaviourComponent)
		        else
		            ulong local6 = 0
		        endif
                

		        if (behaviourTree != 0)
                    goto INSN_18268DA8D
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != CombatServantBehaviourComponent)
                    goto INSN_18268DA3D
                endif

		        INSN_18268DA3D:
		        ulong local8 = 0

		        if (behaviourTree != 0)
                    goto INSN_18268DA8D
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != GenericEnemyBehaviourComponent)
                    goto INSN_18268DA76
                endif

		        INSN_18268DA76:
		        ulong local9 = 0

		        if (behaviourTree == 0)
                    goto INSN_18268DA95
                endif
		          = behaviourTree.
		        return local9

		        INSN_18268DA8D:
		        return True
		    endif
            
		    ulong local10 = 0
		    return local10
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveComponent
	System.Boolean IsFleeing()

		ProjectM.BehaviourTreeBindingAuthoring component = base.GetComponent<ProjectM.BehaviourTreeBindingAuthoring>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local3) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Behaviours.BehaviourTreeComponent behaviourTree = component.BehaviourTree

		    if (behaviourTree != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == VillagerBehaviourComponent)
		        else
		            ulong local6 = 0
		        endif
                

		        if (behaviourTree != 0)
                    goto INSN_18268D901
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != GenericFleeingBehaviourComponent)
                    goto INSN_18268D8F4
                endif

		        INSN_18268D8F4:
		        ulong local8 = 0

		        if (behaviourTree == 0)
                    goto INSN_18268D909
                endif

		        INSN_18268D901:
		        return True
		    endif
            
		    ulong local9 = 0
		    return local9
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveComponent
	System.Void AddMiscAiGameplayData(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager)
		ulong local3 = 0

		ProjectM.BehaviourTreeBindingAuthoring component = base.GetComponent<ProjectM.BehaviourTreeBindingAuthoring>()
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Behaviours.BehaviourTreeComponent behaviourTree = component.BehaviourTree

		    if (behaviourTree != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == VillagerBehaviourComponent)
		        else
		            ulong local9 = 0
		        endif
                

		        if (behaviourTree != 0)
                    goto INSN_18268D164
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != CombatServantBehaviourComponent)
                    goto INSN_18268D115
                endif

		        INSN_18268D115:
		        ulong local10 = 0

		        if (behaviourTree != 0)
                    goto INSN_18268D164
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != GenericEnemyBehaviourComponent)
                    goto INSN_18268D14E
                endif

		        INSN_18268D14E:
		        ulong local11 = 0

		        if (behaviourTree == 0)
                    goto INSN_18268D168
                endif
		          = behaviourTree.

		        INSN_18268D164:
		    else
		        ulong local12 = 0
		    endif
            
		    ulong local13 = 0

		    ProjectM.BehaviourTreeBindingAuthoring component2 = base.GetComponent<ProjectM.BehaviourTreeBindingAuthoring>()
		    ulong local16 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(component2, local16) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_18268D287
            endif
		    ProjectM.Behaviours.BehaviourTreeComponent behaviourTree2 = component2.BehaviourTree

		    if (behaviourTree2 == 0)
                goto INSN_18268D287
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != VillagerBehaviourComponent)
                goto INSN_18268D23D
            endif

		    INSN_18268D23D:
		    ulong local19 = 0

		    if (behaviourTree2 != 0)
                goto INSN_18268D283
            endif
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != GenericFleeingBehaviourComponent)
                goto INSN_18268D276
            endif

		    INSN_18268D276:
		    ulong local20 = 0

		    if (behaviourTree2 == 0)
                goto INSN_18268D287
            endif

		    INSN_18268D283:

		    INSN_18268D287:
		    ulong local21 = 0

		    System.Boolean boolean3 = .AddComponentData<ProjectM.MiscAiGameplayData>(entity, local3) //(Entity entity, T componentData)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.AiMove_Shared>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveComponent
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveComponent
	static ProjectM.PrefabGUID <Convert>g__GetSettingsPrefabGuid|11_0(ProjectM.Unit_StatsSettings_Asset asset)
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(asset, local2) //(Object x, Object y)

		if (boolean != False)
		    ulong local4 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet
		    return workingSet
		endif
        

		ProjectM.PrefabGUID prefabGuid = asset.PrefabGuid
		return prefabGuid
		throw new System.NullReferenceException()


