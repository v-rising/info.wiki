Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Spellblock/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local5 = 0

		ProjectM.Gameplay.Scripting.Script_Buff_Spellblock_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_Spellblock_DataServer>()

		game.SetComponentImmediate<ProjectM.LifeTime>()

		if (component != 0)

		    game.SetComponentImmediate<ProjectM.LifeTime>(local2, local2) //(Entity entity, T component)

		    if (component != 0)
		        ulong local8 = 0

		        [instruction error - managed method being called is null]
		        ulong local9 = 0

		        [instruction error - managed method being called is null]

		        if (component == 0)
		            ulong local10 = 0

		            System.Boolean isCasting = local8.IsCasting()

		            if (isCasting != False)

		                game.SetComponentImmediate<ProjectM.LifeTime>(local10, local9) //(Entity entity, T component)

		                if (isCasting != False)

		                    System.Boolean boolean = local12.HasFlag(local13) //(Enum flag)

		                    if (boolean == False)

		                        Unity.Entities.Entity owner = game.GetOwner()

		                        System.Boolean boolean2 = game.TryInstantiateBuffEntityImmediate()

		                        if (boolean2 != False)

		                            ProjectM.LifeTime component2 = game.GetComponent<ProjectM.LifeTime>(owner) //(Entity entity)

		                            game.SetComponentImmediate<ProjectM.LifeTime>()

		                            Unity.Transforms.Translation component3 = .GetComponent<Unity.Transforms.Translation>()
		                              = component3.

		                            Unity.Transforms.Rotation component4 = .GetComponent<Unity.Transforms.Rotation>()

		                            game.PlaySequenceOnPosition()

		                            game.Destroy()
		                        endif
                                
		                    endif
                            
		                endif
                        
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_Spellblock/Server
	System.Void .ctor()

		base..ctor()
		return


