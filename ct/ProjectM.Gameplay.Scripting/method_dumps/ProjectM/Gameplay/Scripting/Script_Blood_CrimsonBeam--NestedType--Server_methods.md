Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataServer>()
		ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		ulong local5 = 0

		scheduledFunctionDelegate..ctor(local5, {'Tick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		game.ScheduleFunction()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = game.TryGetOwner()

		if (boolean != False)

		    ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataShared>()
		    Unity.Mathematics.float3 boxOffset = component.BoxOffset

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement> buffer2 = .GetBuffer<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement>()

		    Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		      = component2.

		    Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInBox = ProjectM.Scripting.Game/Physics.GetEntitiesInBox()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        T current = .Current

		        System.Boolean boolean3 = .CheckConditionGroup()

		        if (boolean3 != False)

		            [instruction error - managed method being called is null]

		            if (boolean3 == False)

		                System.Boolean boolean4 = ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Server.TryFindHitElementIndex()

		                if (boolean4 != False)
                            goto INSN_1836EF5A2
                        endif
		                System.Single deltaTime = game.DeltaTime

		                System.Int32 int32 = .Add()

		                INSN_1836EF5A2:

		                T item = .Item
		                  = .

		                .set_Item()
		            endif
                    

		            .Dispose()

		            if (local35 != 0)
                        goto INSN_1836EF6A0
                    endif
		        endif
                
		        return

		        INSN_1836EF6A0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Server
	static System.Void Tick(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		System.Boolean boolean = game.HasOwner()

		if (boolean != False)

		    Unity.Entities.Entity owner = game.GetOwner()
		    game. = constant17
		      = owner.
		    game. = 
		      = owner.
		    game. = constant17
		      = owner.
		    game. = 
		      = owner.
		    game. = constant17
		      = owner.
		    game. = 
		      = owner.
		    game. = constant17
		      = owner.
		    game. = 

		    if (boolean == False)
		        game.DependenciesInitialized = constant18
		          = owner.
		        game. = 
		          = owner.
		        game. = constant18
		          = owner.
		        game. = 
		          = owner.
		        game. = constant18
		          = owner.
		        game. = 
		          = owner.
		        game. = owner

		        ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataServer component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataServer>()
		        System.Single resourceModifier = component.DamageParameters.ResourceModifier

		        Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement> buffer = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement>()
		        ulong local22 = 0

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_1836ECA71
                endif

		        T item = .Item
		          = .

		        System.Boolean boolean2 = game.TryGetComponent<ProjectM.Health>(owner, local22) //(Entity entity, T& component)

		        if (boolean2 == False)
                    goto INSN_1836ECA4C
                endif

		        System.Boolean boolean3 = game.TryGetComponent<ProjectM.Health>()

		        if (boolean3 == False)
                    goto INSN_1836ECA4C
                endif

		        System.Single single = ProjectM.HealUtility.CalculateHealing()

		        System.Boolean isAllies = game.IsAllies()

		        if (isAllies == False)
                    goto INSN_1836EC96A
                endif

		        System.Single single2 = ProjectM.HealUtility.CalculateHealing()

		        game.DealHealing()

		        INSN_1836EC96A:

		        game.DealDamage()

		        System.Boolean isOragnicTarget = ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Server.IsOragnicTarget()

		        if (isOragnicTarget == False)
                    goto INSN_1836ECA17
                endif
		        single2 = single

		        game.DealHealing()

		        INSN_1836ECA17:

		        game.CreateGameplayEvent()

		        Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement> buffer2 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement>()

		        INSN_1836ECA4C:
		        local22 += 1

		        System.Int32 length2 = .Length

		        INSN_1836ECA71:

		        .Clear()
		        ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate scheduledFunctionDelegate = new ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate()
		        ulong local39 = 0

		        scheduledFunctionDelegate..ctor(local39, {'Tick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        game.ScheduleFunction()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Server
	static System.Boolean TryFindHitElementIndex(Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitElement> buffer, Unity.Entities.Entity entity, System.Int32& result)
		ulong local3 = 0

		System.Int32 length = buffer.Length

		if (length > 0)

		    T item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_1836ECBC9
            endif
		    local3 += 1

		    System.Int32 length2 = buffer.Length
		endif
        
		ulong local8 = 0
		return local8

		INSN_1836ECBC9:
		result.m_value = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Server
	static System.Boolean IsOragnicTarget(ProjectM.Scripting.ServerGameManager& game, Unity.Entities.Entity target)

		System.Boolean boolean = game.TryGetComponent<ProjectM.EntityCategory>()

		if (boolean != False)

		    if (local2 <= 6)

		        if (local2 < 6)
		            return True
		        endif
                
		        ulong local4 = 0
		        return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Server
	System.Void .ctor()

		base..ctor()
		return


