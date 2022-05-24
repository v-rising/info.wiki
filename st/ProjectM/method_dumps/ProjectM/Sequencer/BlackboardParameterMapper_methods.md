Type: BlackboardParameterMapper


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BlackboardParameterMapper
	System.Int32 get_CurrentVersion()
		return 1



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BlackboardParameterMapper
	static ProjectM.Sequencer.BlackboardParameterMapper CreateNew(System.String guid)
		guid. = il2cppMethodInfo
		guid.m_stringLength = 0
		return guid



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BlackboardParameterMapper
	System.Int32 GetHashCode()
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.BlackboardParameterMapper
	System.Int32 GetDeterministicHash(UnityEngine.Object sourceAsset)

		System.Type type = .GetType()

		System.String fullName = type.FullName

		System.Int32 hashCode = fullName.GetHashCode()

		fullName..ctor(hashCode) //(Int32 seed)
		//UNKNOWN CLASS OFFSET READ HERE
		  = hashCode.
		System.Int64 local8 = 1
		ulong local10 = 0

		System.Int32 int32 = .Generate(local10, hashCode, local8) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		Stunlock.Sequencer.SocketDefaultValue defaultValue = this.DefaultValue
		System.Int64 local15 = defaultValue * 0x6E050B01
		ulong local16 = 0
		System.Int64 local17 = local10 * 0x7F3DD499
		Stunlock.Sequencer.SocketDefaultValue local18 = defaultValue * local16
		Stunlock.Sequencer.SocketDefaultValue local19 = local18 * local16
		local19 += local17
		local10 += local19
		System.Int64 local21 = 1
		local17 += local10

		System.Int32 int322 = local19.Generate(int32, local17, local21) //(Int32 currentHash, Int32 currentSettingHash, Boolean use)
		return int322
		throw new System.NullReferenceException()


