Type: EvaluateCastOptions


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptions
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local3 = 0

		Unity.Entities.Entity item = .Item
		Unity.Entities.Entity subject = context.Subject
		Unity.Entities.BufferFromEntity`1<ProjectM.Behaviours.CastOptionStateBuffer> getCastOptionStateBuffer = jobData.GetCastOptionStateBuffer
		  = jobData.
		ulong local9 = 0

		System.Boolean boolean = .HasComponent(item) //(Entity entity)
		ulong local11 = 0

		if (boolean != False)

		    ProjectM.Behaviours.BehaviourTreeState item2 = .Item
		    ProjectM.Behaviours.GenericEnemyState local13 = item2.Value

		    Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		    System.Int32 length = .Length

		    if (length > 0)

		        T item4 = .Item
		          = .

		        if (local13 == )
                    goto INSN_18283E6C6
                endif
		        local11 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    ulong local19 = 0

		    [instruction error - managed method being called is null]
		    ulong local20 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)
                goto INSN_18283E6F9
            endif
		    Unity.Entities.Entity subject2 = context.Subject

		    Unity.Entities.Entity entity = .CreateEntity()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		    Unity.Entities.Entity subject3 = context.Subject
		    ProjectM.Behaviours.PrivateField`1<Unity.Entities.Entity> requestEntityRegister = this.RequestEntityRegister

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    INSN_18283E6C6:
		    System.Int32 local32 = requestEntityRegister.BlackboardIndex

		    T item5 = .Item
		      = .

		    INSN_18283E6F9:
		    System.Int64 local34 = 1
		    return local34



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptions
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.PrivateField`1<Unity.Entities.Entity> requestEntityRegister = this.RequestEntityRegister

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(requestEntityRegister) //(PrivateField`1 register)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    if (item != 2)
		        return 2
		    endif
            

		    .set_Item()

		    context.WriteToBlackboard<Unity.Entities.Entity>()

		    context.WriteToBlackboard<Unity.Entities.Entity>()

		    context.WriteToBlackboard<Unity.Entities.Entity>()

		    context.WriteToBlackboard<Unity.Entities.Entity>()
		    ProjectM.Behaviours.PrivateField`1<Unity.Entities.Entity> requestEntityRegister2 = this.RequestEntityRegister
		    ulong local17 = 0

		    [instruction error - managed method being called is null]
		    System.Int32 local18 = requestEntityRegister2.BlackboardIndex

		    context.WriteToBlackboard<Unity.Entities.Entity>()
		endif
        

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = this.Initialize(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.EvaluateCastOptions
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.PrivateField`1<Unity.Entities.Entity> requestEntityRegister = this.RequestEntityRegister

		Unity.Entities.Entity entity = context.ReadFromBlackboard<Unity.Entities.Entity>(requestEntityRegister) //(PrivateField`1 register)
		ProjectM.Behaviours.PrivateField`1<Unity.Entities.Entity> requestEntityRegister2 = this.RequestEntityRegister
		ulong local6 = 0

		[instruction error - managed method being called is null]
		System.Int32 local7 = requestEntityRegister2.BlackboardIndex

		context.WriteToBlackboard<Unity.Entities.Entity>()

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    .set_Item()
		endif
        
		return


