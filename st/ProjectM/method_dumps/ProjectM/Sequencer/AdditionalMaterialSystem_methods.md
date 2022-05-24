Type: AdditionalMaterialSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem
	Unity.Collections.NativeList`1<ProjectM.Sequencer.AdditionalMaterialSystem/MaterialEntry> GetMaterialEntries()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._MaterialEntries = local1

		Unity.Entities.World world = base.World

		ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid existingSystem = world.GetExistingSystem<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid>()
		this._AdditionalMaterialSystem_Hybrid = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Sequencer.AdditionalMaterialSystem_Dots existingSystem2 = world2.GetExistingSystem<ProjectM.Sequencer.AdditionalMaterialSystem_Dots>()
		this._AdditionalMaterialSystem_Dots = existingSystem2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem
	System.Void OnUpdate()
		ulong local1 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    ulong local4 = 0
		      = .
		      = .

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = this.Exists(local4) //(Entity entity)

		    if (boolean != False)
		        ulong local8 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        Stunlock.Sequencer.SequenceAssetReferences componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<Stunlock.Sequencer.SequenceAssetReferences>(entityManager2, local8) //(EntityManager manager, Entity entity)
		        System.Collections.Generic.List`1<UnityEngine.Object> objects = componentData.Objects
		        ulong local12 = 0

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        System.Boolean boolean2 = this.HasComponent<ProjectM.Hybrid.UseHybridModel>(local12) //(Entity entity)

		        if (boolean2 == False)
		            ulong local15 = 0

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            System.Boolean boolean3 = this.HasComponent<ProjectM.ParticleSettings>(local15) //(Entity entity)

		            if (boolean3 == False)
		                ProjectM.Sequencer.AdditionalMaterialSystem_Dots _AdditionalMaterialSystem_Dots = this._AdditionalMaterialSystem_Dots

		                _AdditionalMaterialSystem_Dots.AddAdditionalMaterial()
		            else
		                ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid _AdditionalMaterialSystem_Hybrid = this._AdditionalMaterialSystem_Hybrid

		                _AdditionalMaterialSystem_Hybrid.AddAdditionalMaterial()
		            endif
                    
		            local1 += 1

		            System.Int32 length2 = .Length
		        endif
                

		        .Clear()
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AdditionalMaterialSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


