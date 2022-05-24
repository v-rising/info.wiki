Type: ModificationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	ProjectM.ModificationIDs get_ModificationIDs()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	System.Void set_ModificationIDs(ProjectM.ModificationIDs value)
		this.<ModificationIDs>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.DetectModificationLeaksSystem existingSystem = world.GetExistingSystem<ProjectM.DetectModificationLeaksSystem>()
		this._DetectModificationLeaksSystem = existingSystem
		ulong local4 = 0

		ProjectM.BurstableIdGenerator burstableIdGenerator = ProjectM.BurstableIdGenerator.Create()
		ulong local6 = 0

		ProjectM.BurstableIdGenerator burstableIdGenerator2 = ProjectM.BurstableIdGenerator.Create()
		ulong local9 = 0
		this.<ModificationIDs>k__BackingField = burstableIdGenerator

		base.Enabled = local9
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	ProjectM.ModificationStructure GetModificationStruct()
		this. = constant1
		this.m_StatePtr = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	System.Void OnDestroy()
		ulong local1 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.CompleteAllJobs()
		ProjectM.ModificationIDs ModificationIDs = this.<ModificationIDs>k__BackingField

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	System.String ProjectM.IPersistentSystemSerializer.get_PersistentIdentifier()
		return "ModificationSystem"



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	System.Void Serialize(Stunlock.Network.NetBufferOut& netBuffer)
		ProjectM.ModificationIDs ModificationIDs = this.<ModificationIDs>k__BackingField

		System.Int32 int32 = .NewId()

		System.Int32 int322 = .NewId()

		netBuffer.Write(int32) //(Int32 source)
		int32 = int322

		netBuffer.Write(int32) //(Int32 source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	System.Void Deserialize(Stunlock.Network.NetBufferIn& netBuffer)
		ulong local2 = 0

		System.Int32 int32 = netBuffer.ReadInt32()

		System.Int32 int322 = netBuffer.ReadInt32()
		ProjectM.ModificationIDs ModificationIDs = this.<ModificationIDs>k__BackingField

		.InitializeState(int32) //(Int32 generatorState)
		int32 = int322

		.InitializeState(int32) //(Int32 generatorState)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


