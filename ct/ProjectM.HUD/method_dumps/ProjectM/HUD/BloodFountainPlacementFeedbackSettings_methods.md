Type: BloodFountainPlacementFeedbackSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.HUD.BloodFountainPlacementFeedbackSettings
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local3 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		StunLocalization.LocalizationKey lK_Message = this.LK_Message
		StunLocalization.LocalizationKey lK_Calculating = this.LK_Calculating

		System.Boolean boolean = conversionSystem.AddComponentData<ProjectM.HUD.BloodFountainPlacementFeedbackSettingsSingleton>()

		Unity.Entities.DynamicBuffer`1<ProjectM.HUD.BloodFountainPlacementFeedbackLevel> dynamicBuffer = .AddBuffer<ProjectM.HUD.BloodFountainPlacementFeedbackLevel>(entity) //(Entity entity)
		ProjectM.HUD.BloodFountainPlacementFeedbackLevel[] levels = this.Levels
		ulong local11 = 0
		System.Int32 length = levels.Length

		if (local11 < length)
		    System.Int32 0 = 0
		    ProjectM.HUD.BloodFountainPlacementFeedbackLevel bloodFountainPlacementFeedbackLevel = levels[]

		    System.Int32 int32 = .Add(entity) //(T elem)
		    local11 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.HUD.BloodFountainPlacementFeedbackSettings
	System.Void .ctor()

		base..ctor()
		return


