Type: AbilityCastAimPreviewComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastAimPreviewComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent aimPreviewPrefab = this.AimPreviewPrefab
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(aimPreviewPrefab, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent aimPreviewPrefab2 = this.AimPreviewPrefab

		    ProjectM.AimPreviewBaseComponent component = aimPreviewPrefab2.GetComponent<ProjectM.AimPreviewBaseComponent>()
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local11) //(Object x, Object y)

		    if (boolean2 == False)
		        ulong local13 = 0

		        [instruction error - managed method being called is null]
		        ProjectM.PrefabGuidComponent specificDataTarget = this.SpecificDataTarget
		        ulong local16 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(specificDataTarget, local16) //(Object x, Object y)

		        if (boolean3 != False)
		            ProjectM.PrefabGuidComponent specificDataTarget2 = this.SpecificDataTarget

		            System.Int32 guidHash = specificDataTarget2.GuidHash
		        endif
                
		        ProjectM.PrefabGuidComponent aimPreviewPrefab3 = this.AimPreviewPrefab
		        ulong local22 = 0

		        System.Int32 guidHash2 = aimPreviewPrefab3.GuidHash
		        System.Boolean showForNonLocal = this.ShowForNonLocal

		        System.Boolean boolean4 = .AddComponentData<ProjectM.AbilityCastAimPreview>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastAimPreviewComponent
	System.Void .ctor()

		base..ctor()
		return


