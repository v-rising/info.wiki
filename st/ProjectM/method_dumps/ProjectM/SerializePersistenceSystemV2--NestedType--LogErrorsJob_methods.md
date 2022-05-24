Type: LogErrorsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/LogErrorsJob
	System.Void Execute()
		ulong local2 = 0

		System.Int32 length = this.Length

		if (local2 < length)

		    System.Int32 item = this.Item

		    System.Type type = Unity.Entities.TypeManager.GetType(item) //(Int32 typeIndex)

		    System.String fullName = type.FullName

		    System.String string = System.String.Concat("[PersistenceV2.LogErrorIfComponentSaved] Component '", fullName, "' was passed through serialization for Persistence, and is tagged for error logging in case that would happen.") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    local2 += 1
		endif
        

		if (local2 == 0)
            goto INSN_184739704
        endif

		System.String string2 = local2.ToString()

		INSN_184739704:

		System.String string3 = System.String.Concat("When logging errors, got an exception: ", string2) //(String str0, String str1)

		UnityEngine.Debug.LogError(string3) //(Object message)
		return
		throw new System.NullReferenceException()


