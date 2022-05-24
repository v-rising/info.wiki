Type: MaterialPropertySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem
	Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialPropertySystem/Entry> GetEntries()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Sequencer.MaterialPropertySystem_Hybrid existingSystem = world.GetExistingSystem<ProjectM.Sequencer.MaterialPropertySystem_Hybrid>()
		this._MaterialPropertySystem_Hybrid = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.Sequencer.MaterialPropertySystem_Dots existingSystem2 = world2.GetExistingSystem<ProjectM.Sequencer.MaterialPropertySystem_Dots>()
		this._MaterialPropertySystem_Dots = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Sequencer.SequencerEntityAssociationSystem existingSystem3 = world3.GetExistingSystem<ProjectM.Sequencer.SequencerEntityAssociationSystem>()
		this._SequencerEntityAssociationSystem = existingSystem3
		ulong local10 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._Entries = local10
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem
	System.Void OnUpdate()
		ulong local1 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		    ProjectM.Sequencer.SequencerEntityAssociationSystem _SequencerEntityAssociationSystem = this._SequencerEntityAssociationSystem
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean = .ContainsKey()

		    if (boolean != False)
		        ProjectM.Sequencer.SequencerEntityAssociationSystem _SequencerEntityAssociationSystem2 = this._SequencerEntityAssociationSystem

		        Unity.Entities.Entity item2 = .Item
		    else
		    endif
            

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = this.Exists()

		    if (boolean2 == False)
                goto INSN_182F03FE5
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = this.HasComponent<ProjectM.Hybrid.UseHybridModel>()

		    if (boolean3 != False)
                goto INSN_182F03FBF
            endif

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean4 = this.HasComponent<ProjectM.ParticleSettings>()

		    if (boolean4 != False)
                goto INSN_182F03FBF
            endif
		    ProjectM.Sequencer.MaterialPropertySystem_Dots _MaterialPropertySystem_Dots = this._MaterialPropertySystem_Dots

		    _MaterialPropertySystem_Dots.AddChange()

		    INSN_182F03FBF:
		    ProjectM.Sequencer.MaterialPropertySystem_Hybrid _MaterialPropertySystem_Hybrid = this._MaterialPropertySystem_Hybrid

		    _MaterialPropertySystem_Hybrid.AddChange()

		    INSN_182F03FE5:

		    System.String string = System.String.Format("Entity {0} doesn't exist.", boolean4) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local1 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.MaterialPropertySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


