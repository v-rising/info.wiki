Type: Script_BouncingProjectile


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BouncingProjectile
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> projectilePrefab = this.Settings.ProjectilePrefab
		ulong local5 = 0

		if (projectilePrefab != 0)

		    System.Boolean isReferenceSet = projectilePrefab.IsReferenceSet

		    if (isReferenceSet == False)

		        ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>(entity) //(Entity entity)
		        System.Int32 local9 = componentData.GuidHash
		    endif
            

		    ProjectM.Gameplay.Scripting.BouncingProjectileData bouncingProjectileData = .Convert()
		    System.Int32 targetFilterConditionId = bouncingProjectileData.TargetFilterConditionId
		    System.Single healModifierPerBounce = bouncingProjectileData.HealModifierPerBounce
		    ProjectM.Gameplay.Scripting.TieBreakerType tieBreakerType = bouncingProjectileData.TieBreakerType

		    System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_BouncingProjectile_DataServer>()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BouncingProjectile
	System.Void .ctor()
		ulong local1 = 0
		this.Settings = constant1
		this.Settings = local4
		this.Settings = local1
		this.Settings = 0

		base..ctor()
		return


