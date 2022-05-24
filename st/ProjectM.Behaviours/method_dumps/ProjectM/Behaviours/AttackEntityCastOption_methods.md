Type: AttackEntityCastOption


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOption
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = this.TickLogic(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)

		if (behaviourTreeResult == 2)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    context.WriteToBlackboard<System.Int32>()
		else

		    this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		endif
        
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOption
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.PrivateField`1<System.Int32> initialCastsCompletedRegister = this.InitialCastsCompletedRegister

		System.Int32 int32 = context.ReadFromBlackboard<System.Int32>(initialCastsCompletedRegister) //(PrivateField`1 register)

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = this.TickLogic(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		System.Int32 local9 = behaviourTreeResult.value__

		if (behaviourTreeResult == 2)
		else

		    if (local9 == 0)

		        this.SetCooldown(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		    endif
            

		    this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)

		    this.SetCooldown(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)

		    this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		    ulong local13 = 0
		endif
        
		return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOption
	ProjectM.Behaviours.BehaviourTreeResult TickLogic(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit()

		if (boolean != False)

		    Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Mathematics.float2>()

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)
		    else

		        System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)
		        System.Boolean local12 = boolean3 == False
		    endif
            

		    if (local12 == False)
                goto INSN_180EA960C
            endif

		    if (this.InterruptCastOnTargetDeath == 0)
                goto INSN_180EA960C
            endif
		    ProjectM.Behaviours.OptionalSharedField`1<System.Boolean> interruptCastOnTargetDeath = this.InterruptCastOnTargetDeath

		    System.Boolean boolean4 = context.ReadFromBlackboard<System.Boolean>(interruptCastOnTargetDeath) //(OptionalSharedField`1 register)

		    if (boolean4 == False)
                goto INSN_180EA960C
            endif
		      = boolean4.
		    interruptCastOnTargetDeath.HasValue = constant36
		      = boolean4.
		    interruptCastOnTargetDeath. = 
		      = boolean4.
		    interruptCastOnTargetDeath. = constant36
		      = boolean4.
		    interruptCastOnTargetDeath. = 
		      = boolean4.
		    interruptCastOnTargetDeath. = constant36
		      = boolean4.
		    interruptCastOnTargetDeath. = 
		      = boolean4.
		    interruptCastOnTargetDeath. = constant36
		      = boolean4.
		    interruptCastOnTargetDeath. = 
		      = boolean4.
		      = boolean4.
		    interruptCastOnTargetDeath. = constant36
		    interruptCastOnTargetDeath. = 
		    interruptCastOnTargetDeath. = boolean4

		    INSN_180EA960C:

		    if (constant38 != 0)
                goto INSN_180EA97AA
            endif

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .

		    if (local12 != False)
                goto INSN_180EA971F
            endif
		    Unity.Entities.Entity subject = context.Subject

		    [instruction error - managed method being called is null]

		    if (item2 == 0)
                goto INSN_180EA96CE
            endif

		    System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_180EA96CE
            endif

		    T item3 = .Item
		      = .

		    if (item3 != 0)
                goto INSN_180EA971F
            endif

		    INSN_180EA96CE:

		    T item4 = .Item
		      = .

		    context.WriteToBlackboard<Unity.Mathematics.float2>()

		    INSN_180EA971F:
		    ProjectM.Behaviours.PrivateField`1<Unity.Mathematics.float2> lastTargetPos = this.LastTargetPos

		    Unity.Mathematics.float2 float2 = context.ReadFromBlackboard<Unity.Mathematics.float2>(lastTargetPos) //(PrivateField`1 register)

		    .set_Item()

		    INSN_180EA97AA:

		    System.Int32 int32 = context.ReadFromBlackboard<Unity.Mathematics.float2>()

		    System.Boolean boolean6 = this.CastAbility(int32, context, jobData) //(Int32 abilityIndex, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)

		    if (boolean6 != False)
                goto INSN_180EA97E3
            endif
		endif
        

		INSN_180EA97E3:
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOption
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOption
	ProjectM.Behaviours.BehaviourTreeResult Finish(ProjectM.Behaviours.BehaviourTreeResult result, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		System.Int32 local4 = result.value__

		if (result == 0)

		    this.SetCooldown(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		endif
        

		this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOption
	System.Void Cleanup(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		ulong local5 = 0
		  = .
		  = .
		  = .
		  = .

		[instruction error - managed method being called is null]

		.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOption
	System.Boolean CastAbility(System.Int32 abilityIndex, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		System.Int32 length = .Length

		if (abilityIndex < length)

		    T item2 = .Item
		      = .

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        T item3 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        [instruction error - managed method being called is null]
		    else

		        UnityEngine.Debug.LogError("Unit tried to cast an ability whose element in the AbilityGroupSlotBuffer pointed to a null entity. Dont think this should ever happen but not entirely sure, logging here to see if it ever does! Cast denied.") //(Object message)
		    endif
            
		    ulong local17 = 0
		endif
        
		return local17



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AttackEntityCastOption
	System.Void SetCooldown(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		if (jobData.CooldownsDisabled == False)
		    ProjectM.Behaviours.SharedField`1<System.Int32> abilityIndexRegister = this.AbilityIndexRegister

		    System.Int32 int32 = context.ReadFromBlackboard<System.Int32>(abilityIndexRegister) //(SharedField`1 register)
		    Unity.Entities.Entity subject = context.Subject
		      = jobData.
		    ulong local7 = 0
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot = jobData.GetAbilityGroupSlot
		    Unity.Entities.LookupCache m_Cache = jobData.GetAbilityGroupSlot.m_Cache
		      = jobData.

		    System.Boolean boolean = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityGroupStateEntity()

		    if (boolean != False)

		        System.Boolean boolean2 = ProjectM.Behaviours.AiAbilityHelpers.TryGetAbilityGroupStateEntity()

		        if (boolean2 != False)

		            System.Boolean boolean3 = int32.HasComponent(subject) //(Entity entity)

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<T> item = .Item

		                Unity.Entities.Entity previousAbilityEntity = ProjectM.AbilityHelpers.GetPreviousAbilityEntity()
		                ProjectM.Behaviours.SharedField`1<System.Single> cooldownRegister = this.CooldownRegister

		                System.Single single = context.ReadFromBlackboard<System.Single>(cooldownRegister) //(SharedField`1 register)
		                  = jobData.
		                  = jobData.
		                Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot2 = jobData.GetAbilityGroupSlot
		                Unity.Entities.LookupCache m_Cache2 = jobData.GetAbilityGroupSlot.m_Cache

		                ProjectM.Behaviours.AiAbilityHelpers.SetAbilityCooldown()

		                System.Boolean boolean4 = .HasComponent(previousAbilityEntity) //(Entity entity)

		                if (boolean4 != False)

		                    ProjectM.GlobalCooldown item2 = .Item
		                      = item2.
		                    jobData.GetGlobalCooldown = constant36
		                      = item2.
		                    jobData.GetGlobalCooldown = m_Cache2
		                      = item2.
		                    jobData.GetGlobalCooldown = constant36
		                      = item2.
		                    jobData.GetGlobalCooldown = m_Cache2
		                      = item2.
		                    jobData.GetGlobalCooldown = constant36
		                      = item2.
		                    jobData.GetGlobalCooldown = m_Cache2
		                      = item2.
		                    jobData.GetGlobalCooldown = constant36
		                      = item2.
		                    jobData.GetGlobalCooldown = constant36
		                      = item2.
		                      = item2.
		                    jobData.GetGlobalCooldown = m_Cache2
		                    jobData.GetGlobalCooldown = constant36
		                    jobData.GetGlobalCooldown = item2
		                      = item2.
		                    jobData.GetAbilityBar_Shared = constant38
		                      = item2.
		                    jobData.GetAbilityBar_Shared = m_Cache2
		                      = item2.
		                    jobData.GetAbilityBar_Shared = constant38
		                      = item2.
		                    jobData.GetAbilityBar_Shared = m_Cache2
		                      = item2.
		                    jobData.GetAbilityBar_Shared = constant38
		                      = item2.
		                    jobData.GetAbilityBar_Shared = m_Cache2
		                      = item2.
		                    jobData.GetAbilityBar_Shared = constant38
		                      = item2.
		                    jobData.GetAbilityBar_Shared = m_Cache2
		                      = item2.
		                      = item2.
		                    jobData.GetAbilityBar_Shared = constant38
		                    jobData.GetAbilityBar_Shared = m_Cache2
		                    jobData.GetAbilityBar_Shared = item2
		                endif
                        
		            endif
                    
		            return


