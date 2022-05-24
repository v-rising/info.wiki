Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_PrimaryProc_FreeCast/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_PrimaryProc_FreeCast_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_PrimaryProc_FreeCast_DataShared>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local8 = 0

		statChangeCallbackDelegate..ctor(local8, {'OnDamageDealt' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_PrimaryProc_FreeCast_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_PrimaryProc_FreeCast/Server
	static System.Void OnDamageDealt(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)

		ProjectM.Gameplay.Scripting.BloodBuff_PrimaryProc_FreeCast_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_PrimaryProc_FreeCast_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()

		if (statChangeEvent.StatType == 0)
		    ulong local9 = 0

		    if (local9 > statChangeEvent.Change)
		        Unity.Entities.Entity source = statChangeEvent.Source

		        System.Boolean boolean = .HasFlag(128) //(StatChangeFlag flag)

		        if (boolean != False)

		            ProjectM.Blood component3 = .GetComponent<ProjectM.Blood>()
		            ulong local15 = 0

		            System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		            if (boolean == False)
		            endif
                    

		            System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		            ulong local20 = 0

		            Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		            Unity.Entities.Entity owner2 = game.GetOwner()

		            System.Boolean boolean2 = game.TryInstantiateBuffEntityImmediate()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_PrimaryProc_FreeCast/Server
	System.Void .ctor()

		base..ctor()
		return


