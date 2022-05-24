Type: GenericCombatMovement


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GenericCombatMovement
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		System.Int32 80 = 80

		T item = .Item
		  = .

		T item2 = .Item
		  = .
		  = .
		  = .
		  = .

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local14 = 0

		Unity.Mathematics.Random random = jobData.GetRandom()

		.UpdateCircleDirectionAndDistance()
		ulong local18 = 0

		jobData.SetRandom(local14) //(Random random)
		Unity.Entities.Entity subject = context.Subject

		.set_Item(subject, local18) //(Entity entity, T value)
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GenericCombatMovement
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		System.Int32 80 = 80
		ProjectM.Behaviours.SharedField`1<Unity.Entities.Entity> entityRegister = this.EntityRegister
		ulong local6 = 0

		Unity.Entities.Entity entity = context.ReadFromBlackboard<System.Double>(entityRegister) //(PrivateField`1 register)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        T item = .Item
		        Unity.Entities.Entity subject = context.Subject
		          = .
		          = .
		          = .

		        T item2 = .Item
		          = .
		          = .
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		        Unity.Entities.Entity subject2 = context.Subject

		        .set_Item(subject2, subject) //(Entity entity, T value)

		        T item3 = .Item
		          = .

		        T item4 = .Item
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

		        T item5 = .Item
		          = .

		        if (item5 > constant45)

		            T item6 = .Item

		            T item7 = .Item
		            Unity.Entities.Entity subject3 = context.Subject

		            ProjectM.MiscAiGameplayData item8 = .Item

		            ProjectM.MiscAiGameplayData item9 = .Item
		              = item9.

		            ProjectM.MiscAiGameplayData item10 = .Item

		            if (constant58 == 0)
		                  = item10.

		                System.Boolean boolean3 = ProjectM.Pathfinding.PathfindingUtility.LineOfSight()

		                if (boolean3 == False)
		                    ProjectM.Behaviours.PrivateField`1<System.Double> lastBlockTimeRegister = this.LastBlockTimeRegister

		                    System.Double double = context.ReadFromBlackboard<System.Double>(lastBlockTimeRegister) //(PrivateField`1 register)

		                    if (boolean3 > False)
                                goto INSN_182846CD5
                            endif
		                    ulong local44 = 0

		                    Unity.Mathematics.Random random = jobData.GetRandom()

		                    .UpdateCircleDirectionAndDistance()
		                    ulong local47 = 0

		                    jobData.SetRandom(local44) //(Random random)
		                    Unity.Entities.Entity subject4 = context.Subject

		                    .set_Item(subject4, local47) //(Entity entity, T value)
		                    ProjectM.Behaviours.PrivateField`1<System.Double> lastBlockTimeRegister2 = this.LastBlockTimeRegister

		                    context.WriteToBlackboard<System.Double>(lastBlockTimeRegister2, local47) //(PrivateField`1 register, T value)
		                endif
                        

		                if (boolean3 == False)
                            goto INSN_182846CE9
                        endif

		                T item11 = .Item
		                  = .
		                  = .
		                  = .
		                  = .

		                System.Single single = Unity.Mathematics.math.distance()

		                if (single <= constant29)
                            goto INSN_182846CE9
                        endif
		                ulong local54 = 0
		                System.Int32 1 = 1

		                ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = this.Exit(local54, 1, context, jobData) //(BehaviourTreeResult result, GenericCombatMovementExitReason exitReason, BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		                return behaviourTreeResult

		                INSN_182846CD5:

		                INSN_182846CE9:

		                T item12 = this.Item
		                  = .
		                 += 2

		                System.Single single2 = this.Get()
		                System.Int32 120 = 120

		                Unity.Entities.DynamicBuffer`1<T> item13 = .Item
		                Unity.Entities.Entity subject5 = context.Subject

		                T item14 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                .Set()
		                Unity.Entities.Entity subject6 = context.Subject

		                .set_Item(subject6, subject5) //(Entity entity, T value)
		            endif
                    
		            System.Int64 local71 = 2
		            ProjectM.Behaviours.SharedField`1<System.Int32> exitReasonRegister = this.ExitReasonRegister

		            context.WriteToBlackboard<System.Double>(exitReasonRegister, local71) //(PrivateField`1 register, T value)

		            this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		            System.Int64 local74 = 1
		            return local74



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GenericCombatMovement
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		this.Cleanup(context, jobData) //(BehaviourTreeExpansionContext& context, BehaviourTreeJobData& jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GenericCombatMovement
	ProjectM.Behaviours.BehaviourTreeResult Exit(ProjectM.Behaviours.BehaviourTreeResult result, ProjectM.Behaviours.GenericCombatMovementExitReason exitReason, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		System.Int32 local5 = exitReason.value__
		System.Int32 local6 = result.value__
		ProjectM.Behaviours.SharedField`1<System.Int32> exitReasonRegister = this.ExitReasonRegister

		context.WriteToBlackboard<System.Int32>(exitReasonRegister, local5) //(SharedField`1 register, T value)

		this.Cleanup()
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.GenericCombatMovement
	System.Void Cleanup(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		.set_Item()
		return


