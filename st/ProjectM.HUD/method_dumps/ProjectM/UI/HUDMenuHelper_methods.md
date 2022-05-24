Type: HUDMenuHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuHelper
	static Unity.Entities.Entity CreateSubMenuEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity parentMenuEntity, ProjectM.UI.HUDMenu subMenu)
		ulong local3 = 0

		Unity.Entities.Entity entity = .CreateEntity()

		.AddComponentObject(entity, subMenu) //(Entity entity, Object componentData)

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add(buffer) //(T elem)
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.HUDMenuHelper
	static Unity.Entities.Entity CreateSubMenuEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity parentMenuEntity, ProjectM.UI.HUDMenu subMenu, Unity.Entities.IComponentData componentData)
		ulong local4 = 0

		Unity.Entities.Entity entity = .CreateEntity()

		.AddComponentObject(entity, subMenu) //(Entity entity, Object componentData)

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<Unity.Entities.IComponentData>()

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Add(buffer) //(T elem)
		return entity


