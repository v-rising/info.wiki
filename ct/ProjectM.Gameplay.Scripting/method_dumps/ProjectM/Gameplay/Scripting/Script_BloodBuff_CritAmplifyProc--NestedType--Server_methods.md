Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_CritAmplifyProc/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_CritAmplifyProc_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_CritAmplifyProc_DataShared>()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local8 = 0

		statChangeCallbackDelegate..ctor(local8, {'OnDamageDealt' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_CritAmplifyProc_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_CritAmplifyProc/Server
	static System.Void OnDamageDealt(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_CritAmplifyProc_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_CritAmplifyProc_DataShared>()

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		Unity.Entities.Entity source = statChangeEvent.Source
		System.Single change = statChangeEvent.Change
		System.Int32 0x1000000 = 1

		System.Boolean boolean = .HasFlag(0x1000000) //(StatChangeFlag flag)

		if (boolean != False)
		    Unity.Entities.Entity entity = statChangeEvent.Entity
		    ulong local15 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean == False)

		        if (statChangeEvent.StatType == 0)
		            ulong local17 = 0

		            if (local17 > change)

		                ProjectM.Blood component3 = .GetComponent<ProjectM.Blood>()
		                ulong local19 = 0

		                System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		                if (local17 == change)
		                endif
                        

		                System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		                ulong local24 = 0

		                Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		                Unity.Entities.Entity owner2 = game.GetOwner()

		                System.Boolean boolean2 = game.TryInstantiateBuffEntityImmediate()
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_CritAmplifyProc/Server
	System.Void .ctor()

		base..ctor()
		return


