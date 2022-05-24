Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_PhysicalBonus/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_PhysicalBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_PhysicalBonus_DataShared>()
		ProjectM.MainDamageType mainType = component.BonusDamageType.MainType
		ProjectM.EntityTypeModifiers materialModifiers = component.BonusDamageType.MaterialModifiers
		System.Single beast = component.BonusDamageType.MaterialModifiers.Beast
		System.Single reinforcedStructure = component.BonusDamageType.MaterialModifiers.ReinforcedStructure
		System.Single wood = component.BonusDamageType.MaterialModifiers.Wood
		System.Single vBlood = component.BonusDamageType.MaterialModifiers.VBlood
		System.Single rawDamageValue = component.BonusDamageType.RawDamageValue

		ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local15 = 0

		statChangeCallbackDelegate..ctor(local15, {'OnDamageDealt' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_PhysicalBonus_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_PhysicalBonus/Server
	static System.Void OnDamageDealt(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.BloodBuff_Warrior_PhysicalBonus_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Warrior_PhysicalBonus_DataShared>()
		ProjectM.MainDamageType mainType = component.BonusDamageType.MainType
		ProjectM.EntityTypeModifiers materialModifiers = component.BonusDamageType.MaterialModifiers
		System.Single beast = component.BonusDamageType.MaterialModifiers.Beast

		Unity.Entities.Entity owner = game.GetOwner()

		if (statChangeEvent.StatType == local3)
		    ulong local15 = 0
		    System.Single change = statChangeEvent.Change

		    if (local15 > change)
		        Unity.Entities.Entity source = statChangeEvent.Source

		        [instruction error - managed method being called is null]

		        if (owner != 0)

		            System.Boolean boolean = game.TryGetComponent<ProjectM.DamageTypeData>()

		            if (boolean != False)

		                ProjectM.Blood component2 = game.GetComponent<ProjectM.Blood>()

		                System.Single lerpedValue = ProjectM.Gameplay.Scripting.Script_BloodBuff_Base.GetLerpedValue()

		                System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		                  = bloodMoonBuffBonus * .

		                game.DealDamage()
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Warrior_PhysicalBonus/Server
	System.Void .ctor()

		base..ctor()
		return


