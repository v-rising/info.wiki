Type: Script_AbilityChargeCooldown


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeCooldown
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns> dynamicBuffer = .AddBuffer<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns>()
		ProjectM.Gameplay.Scripting.CooldownPerSlot[] cooldownsPerSlot = this.CooldownsPerSlot

		while (local4 < cooldownsPerSlot.Length)
		    ProjectM.Gameplay.Scripting.CooldownPerSlot cooldownPerSlot = cooldownsPerSlot[local4]
		    ulong local9 = 0

		    System.Int32 int32 = .Add(local9) //(T elem)
		    ProjectM.Gameplay.Scripting.CooldownPerSlot[] cooldownsPerSlot2 = this.CooldownsPerSlot
		    local4 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeCooldown
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		if (constant1 == 0)
		endif
        

		syncedCollection.Include<ProjectM.Gameplay.Scripting.AbilityChargeCooldowns>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeCooldown
	System.Void .ctor()

		base..ctor()
		return


