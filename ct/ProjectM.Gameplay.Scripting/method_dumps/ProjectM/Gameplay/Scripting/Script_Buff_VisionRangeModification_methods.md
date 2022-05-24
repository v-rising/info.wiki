Type: Script_Buff_VisionRangeModification


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		if (constant1 == 0)
		endif
        
		ProjectM.CurveReference visionCurve = this.VisionCurve
		System.Single minRange = this.MinRange
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification_DataServer>(entity, local6) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_VisionRangeModification
	System.Void .ctor()
		this.MinRange = 1.5

		base..ctor()
		return


