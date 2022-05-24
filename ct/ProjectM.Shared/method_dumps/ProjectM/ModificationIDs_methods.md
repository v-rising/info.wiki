Type: ModificationIDs


	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationIDs
	static ProjectM.ModificationIDs Create()
		ulong local0 = 0

		ProjectM.BurstableIdGenerator burstableIdGenerator = ProjectM.BurstableIdGenerator.Create()
		ulong local2 = 0

		ProjectM.BurstableIdGenerator burstableIdGenerator2 = ProjectM.BurstableIdGenerator.Create()
		il2cppMethodInfo. = burstableIdGenerator
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationIDs
	ProjectM.ModificationId NewModificationId()

		System.Int32 int32 = this.NewId()
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationIDs
	System.Int32 NewModifiableId()

		System.Int32 int32 = .NewId()
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationIDs
	System.Void GetGeneratorState(System.Int32& modificationIdState, System.Int32& modifiableIdState)

		System.Int32 int32 = this.NewId()
		modificationIdState.m_value = int32

		System.Int32 int322 = .NewId()
		modifiableIdState.m_value = int322
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationIDs
	System.Void InitializeGeneratorState(System.Int32 modificationIdGeneratorState, System.Int32 modifiableIdGenerator)

		this.InitializeState(modificationIdGeneratorState) //(Int32 generatorState)
		modificationIdGeneratorState = modifiableIdGenerator

		.InitializeState(modificationIdGeneratorState) //(Int32 generatorState)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ModificationIDs
	System.Void Dispose()

		this.Dispose()
		return


