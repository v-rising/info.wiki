Type: UseMirrorComponet


	Generated Pseudocode:

	Declaring Type: ProjectM.UseMirrorComponet
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = .AddComponentData<ProjectM.UseMirror>(entity, local5) //(Entity entity, T componentData)

		System.Boolean boolean2 = .AddComponentData<ProjectM.UI.GoToHUDMenu>(entity, local4) //(Entity entity, T componentData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UseMirrorComponet
	System.Void .ctor()

		base..ctor()
		return


