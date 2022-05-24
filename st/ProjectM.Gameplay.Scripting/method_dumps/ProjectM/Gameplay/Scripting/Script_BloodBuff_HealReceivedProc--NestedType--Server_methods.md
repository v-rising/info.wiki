Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_HealReceivedProc/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_HealReceivedProc_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_HealReceivedProc_DataShared>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local8 = 0

		statChangeCallbackDelegate..ctor(local8, {'OnHealingReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_HealReceivedProc_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_HealReceivedProc/Server
	static System.Void OnHealingReceived(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)

		if (statChangeEvent.StatType == 0)

		    ProjectM.Gameplay.Scripting.BloodBuff_HealReceivedProc_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_HealReceivedProc_DataShared>()

		    Unity.Entities.Entity owner = game.GetOwner()

		    ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		    System.Single change = statChangeEvent.Change

		    if (change > 0.5)
		        Unity.Entities.Entity source = statChangeEvent.Source

		        [instruction error - managed method being called is null]

		        if (component2 != 0)
		            Unity.Entities.Entity source2 = statChangeEvent.Source

		            System.Boolean boolean = .HasFlag(512) //(StatChangeFlag flag)

		            if (boolean == False)

		                ProjectM.Blood component3 = .GetComponent<ProjectM.Blood>()

		                ProjectM.Health component4 = .GetComponent<ProjectM.Health>()
		                  = change * .

		                if (boolean == False)
		                endif
                        

		                System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		                ulong local20 = 0

		                Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		                Unity.Entities.Entity owner2 = game.GetOwner()
		                ulong local24 = 0

		                System.Boolean boolean2 = game.TryInstantiateBuffEntityImmediate()
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_HealReceivedProc/Server
	System.Void .ctor()

		base..ctor()
		return


