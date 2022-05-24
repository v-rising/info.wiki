Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		System.ValueTuple`2<ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume_DataServer,ProjectM.Buff> local2 = .GetComponents<ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume_DataServer, ProjectM.Buff>()
		System.Int64 local3 = 2
		  = local2.



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume/Server
	static System.Void OnTrigger(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.ValueTuple`2<ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume_DataServer,ProjectM.Buff> components = .GetComponents<ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume_DataServer, ProjectM.Buff>()
		System.Int32 2 = 2
		  = components.
		  = components.
		  = components.
		  = components.
		  = components.
		  = components.
		  = components.

		ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default

		while (local3 < )
		    System.Int32 0 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = game.TryGetBuff()

		    if (boolean != False)

		        ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		        game.DealDamage()

		        Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		          = component2.

		        Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()

		        Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 != False)

		            T current = .Current

		            [instruction error - managed method being called is null]

		            if (current == 0)

		                game.DealDamage()
		            endif
                    
		            local3 += 1
		            ulong local45 = 0

		            .Dispose()

		            if (local3 != 0)
                        goto INSN_18344C8CF
                    endif

		            if (local3 == 0)
                        goto INSN_18344C814
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_18344C814:

		            .PlaySequenceOnPosition()

		            .Destroy(local3) //(Entity entity)
		        endif
                
		        local3 += 1
		    endwhile
            
		    return

		    INSN_18344C8CF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Gorgon_Rush_Consume/Server
	System.Void .ctor()

		base..ctor()
		return


