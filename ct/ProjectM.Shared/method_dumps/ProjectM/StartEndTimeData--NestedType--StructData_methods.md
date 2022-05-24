Type: StructData


	Generated Pseudocode:

	Declaring Type: ProjectM.StartEndTimeData/StructData
	static System.Void Serialize(ProjectM.StartEndTimeData/StructData settings, Stunlock.Network.NetBufferOut& netBuffer)
		System.Byte local2 = settings.StartHour

		netBuffer.Write()

		netBuffer.Write(local2) //(Byte source)

		netBuffer.Write(local2) //(Byte source)

		netBuffer.Write(local2) //(Byte source)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StartEndTimeData/StructData
	static ProjectM.StartEndTimeData/StructData Deserialize(Stunlock.Network.NetBufferIn& netBuffer)

		System.Byte byte = netBuffer.ReadByte()

		System.Byte byte2 = netBuffer.ReadByte()

		System.Byte byte3 = netBuffer.ReadByte()

		System.Byte byte4 = netBuffer.ReadByte()
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.StartEndTimeData/StructData
	System.Boolean IsWithinSpan(System.Int32 hour, System.Int32 minute)
		System.Int64 local3 = constant1 * 60
		System.Byte startMinute = this.StartMinute
		local3 += startMinute
		System.Byte endHour = this.EndHour
		System.Byte endMinute = this.EndMinute
		System.Int64 local7 = endHour * 60
		System.Int64 local8 = hour * 60
		endMinute += local7
		local8 += minute
		System.Boolean local9 = local8 < local3
		return local9

		if (local3 > local9)
		    ulong local10 = 0
		    return local10
		endif
        
		System.Boolean local11 = local9 < endMinute
		return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.StartEndTimeData/StructData
	System.String GetStartTimeFormatted()

		if (constant6 < 10)

		    System.String string = System.String.Concat("", "0") //(String str0, String str1)
		endif
        

		System.String string2 = this.ToString()

		System.String string3 = System.String.Concat("", string2) //(String str0, String str1)

		System.String string4 = System.String.Concat(string3, ":") //(String str0, String str1)

		if (this.StartMinute >= constant11)
            goto INSN_181F3F2BA
        endif

		System.String string5 = System.String.Concat(string4, "0") //(String str0, String str1)

		INSN_181F3F2BA:

		System.String string6 = .ToString()

		System.String string7 = System.String.Concat(string5, string6) //(String str0, String str1)
		return string7



	Generated Pseudocode:

	Declaring Type: ProjectM.StartEndTimeData/StructData
	System.String GetEndTimeFormatted()

		if (this.EndHour < constant6)

		    System.String string = System.String.Concat("", "0") //(String str0, String str1)
		endif
        

		System.String string2 = .ToString()

		System.String string3 = System.String.Concat("", string2) //(String str0, String str1)

		System.String string4 = System.String.Concat(string3, ":") //(String str0, String str1)

		if (this.EndMinute >= constant11)
            goto INSN_181F3F1E1
        endif

		System.String string5 = System.String.Concat(string4, "0") //(String str0, String str1)

		INSN_181F3F1E1:

		System.String string6 = .ToString()

		System.String string7 = System.String.Concat(string5, string6) //(String str0, String str1)
		return string7


