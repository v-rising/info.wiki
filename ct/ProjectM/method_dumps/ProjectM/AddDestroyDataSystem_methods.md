Type: AddDestroyDataSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AddDestroyDataSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.DestroyState>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._AddDestroyDataQuery = constant15
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AddDestroyDataSystem
	System.Void OnUpdate()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    Unity.Entities.EntityQuery _AddDestroyDataQuery = this._AddDestroyDataQuery

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyState>()

		    .AddComponent(_AddDestroyDataQuery, componentType) //(EntityQuery entityQuery, ComponentType componentType)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AddDestroyDataSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AddDestroyDataSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


