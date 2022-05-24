Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.OutCombatBuffComponent/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.EntityOwner component = game.GetComponent<ProjectM.Velocity>()

		if (component != 0)

		    Unity.Entities.Entity owner = game.GetOwner()

		    ProjectM.Blood component2 = game.GetComponent<ProjectM.Velocity>(owner) //(Entity entity)

		    if (component2 != 0)

		        ProjectM.Blood component3 = game.GetComponent<ProjectM.Blood>()

		        ProjectM.Velocity component4 = game.GetComponent<ProjectM.Velocity>()
		          = component4.

		        if (component2 == 0)

		            if (component2 == 0)

		                if (component2 == 0)

		                    ProjectM.OutCombatBuff component5 = game.GetComponent<ProjectM.OutCombatBuff>()

		                    [instruction error - managed method being called is null]

		                    if (component5 == 0)
                                goto INSN_18202BC35
                            endif

		                    System.Single single = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		                    //UNKNOWN CLASS OFFSET READ HERE
		                else

		                    ProjectM.OutCombatBuff component6 = game.GetComponent<ProjectM.OutCombatBuff>()

		                    [instruction error - managed method being called is null]

		                    if (component6 != 0)
                                goto INSN_18202BC35
                            endif

		                    System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()
		                endif
                        

		                game.SetComponentImmediate<ProjectM.OutCombatBuff>()

		                game.SetComponentImmediate<ProjectM.Blood>()
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.OutCombatBuffComponent/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.EntityOwner component = game.GetComponent<ProjectM.OutCombatBuff>()

		if (component != 0)

		    Unity.Entities.Entity owner = game.GetOwner()

		    ProjectM.Blood component2 = game.GetComponent<ProjectM.OutCombatBuff>(owner) //(Entity entity)

		    if (component2 != 0)

		        ProjectM.Blood component3 = game.GetComponent<ProjectM.Blood>()

		        ProjectM.OutCombatBuff component4 = game.GetComponent<ProjectM.OutCombatBuff>()

		        [instruction error - managed method being called is null]

		        if (component4 == 0)

		            System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableFloat>()
		        endif
                

		        game.SetComponentImmediate<ProjectM.OutCombatBuff>()

		        game.SetComponentImmediate<ProjectM.Blood>()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OutCombatBuffComponent/Server
	System.Void .ctor()

		base..ctor()
		return


