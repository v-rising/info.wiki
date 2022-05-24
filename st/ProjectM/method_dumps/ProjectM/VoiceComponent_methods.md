Type: VoiceComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.VoiceMapping voiceMapping = this.VoiceMapping
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(voiceMapping, local6) //(Object x, Object y)

		if (boolean == False)

		    ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		    System.Int32 guidHash = component.GuidHash
		    ProjectM.VoiceData voiceData = new ProjectM.VoiceData()
		    ulong local12 = 0

		    voiceData.FieldGetter(local12, local5, conversionSystem) //(String typeName, String fieldName, Object& val)
		    ProjectM.VoiceMapping voiceMapping2 = this.VoiceMapping
		    voiceData.VoiceMapping = voiceMapping2
		    ProjectM.VoiceMapping voiceMappingFemale = this.VoiceMappingFemale
		    voiceData.VoiceMappingFemale = voiceMappingFemale

		    GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.VoiceData>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VoiceComponent
	System.Void .ctor()

		base..ctor()
		return


