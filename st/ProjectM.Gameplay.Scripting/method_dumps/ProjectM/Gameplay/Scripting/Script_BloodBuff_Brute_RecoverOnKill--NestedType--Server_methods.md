Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_RecoverOnKill/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Buff component = .GetComponent<ProjectM.Buff>()

		ProjectM.Gameplay.Scripting.BloodBuff_Brute_RecoverOnKill_DataShared component2 = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Brute_RecoverOnKill_DataShared>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local8 = 0

		statChangeCallbackDelegate..ctor(local8, {'OnHealingReceived' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Brute_RecoverOnKill_DataShared>()
		ProjectM.Scripting.ServerScriptMapper/OnKillDelegate onKillDelegate = new ProjectM.Scripting.ServerScriptMapper/OnKillDelegate()
		ulong local15 = 0

		onKillDelegate..ctor(local15, {'OnKill' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId2 = game.AddOnKillListener()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_RecoverOnKill/Server
	static System.Void OnHealingReceived(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)

		ProjectM.Gameplay.Scripting.BloodBuff_Brute_RecoverOnKill_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Brute_RecoverOnKill_DataShared>()
		System.Single change = statChangeEvent.Change

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		if (statChangeEvent.StatType == 0)

		    if (change > 1)
		        Unity.Entities.Entity source = statChangeEvent.Source

		        [instruction error - managed method being called is null]

		        if (component2 != 0)
		            Unity.Entities.Entity source2 = statChangeEvent.Source

		            System.Boolean boolean = .HasFlag(512) //(StatChangeFlag flag)

		            if (boolean == False)

		                System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		                if (boolean == False)
		                endif
                        

		                System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		                Unity.Entities.Entity source3 = statChangeEvent.Source

		                System.Boolean boolean2 = .HasFlag(1024) //(StatChangeFlag flag)

		                game.DealHealing()
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_RecoverOnKill/Server
	static System.Void OnKill(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity killed, Unity.Entities.Entity killer, Unity.Entities.Entity source)

		System.Boolean boolean = game.TryGetComponent<ProjectM.EntityCategory>()

		if (boolean != False)

		    if ( == 0)

		        ProjectM.Gameplay.Scripting.BloodBuff_Brute_RecoverOnKill_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Brute_RecoverOnKill_DataShared>()

		        Unity.Entities.Entity owner = game.GetOwner()

		        [instruction error - managed method being called is null]

		        if (owner == 0)

		            ProjectM.Blood component2 = .GetComponent<ProjectM.Blood>()

		            ProjectM.Health component3 = .GetComponent<ProjectM.Health>()

		            [instruction error - managed method being called is null]
		              =  * .

		            if (owner == 0)
		            endif
                    

		            System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		            ulong local19 = 0

		            [instruction error - managed method being called is null]

		            if ( == 0)
                        goto INSN_181C13FFC
                    endif

		            INSN_181C13FFC:
		            EntityCommandBufferSafe commandBuffer = game.CommandBuffer

		            Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Brute_RecoverOnKill/Server
	System.Void .ctor()

		base..ctor()
		return


