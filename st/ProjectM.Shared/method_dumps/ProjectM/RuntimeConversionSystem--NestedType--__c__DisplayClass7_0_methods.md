Type: <>c__DisplayClass7_0


	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem/<>c__DisplayClass7_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RuntimeConversionSystem/<>c__DisplayClass7_0
	System.Void <Convert>b__0(Unity.Entities.World conversionWorld)

		ProjectM.PrefabCollectionConversionSystem existingSystem = conversionWorld.GetExistingSystem<ProjectM.PrefabCollectionConversionSystem>()
		System.Boolean silentConversion = this.silentConversion
		existingSystem.SilentConversion = silentConversion
		return
		throw new System.NullReferenceException()


