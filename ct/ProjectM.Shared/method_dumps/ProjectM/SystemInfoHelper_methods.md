Type: SystemInfoHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.SystemInfoHelper
	static System.String GetSystemInformationString()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("System Information:") //(String value)
		ulong local4 = 0

		[instruction error - managed method being called is null]

		System.String string = System.String.Format("processorFrequency: {0}", stringBuilder2) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string) //(String value)
		ulong local9 = 0

		[instruction error - managed method being called is null]

		System.String string2 = System.String.Concat()

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string2) //(String value)
		ulong local14 = 0

		[instruction error - managed method being called is null]

		System.String string3 = System.String.Concat()

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string3) //(String value)
		ulong local19 = 0

		[instruction error - managed method being called is null]

		System.String string4 = System.String.Concat()

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string4) //(String value)
		ulong local24 = 0

		[instruction error - managed method being called is null]

		System.String string5 = System.String.Format("processorCount: {0}", stringBuilder6) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string5) //(String value)
		ulong local29 = 0

		[instruction error - managed method being called is null]

		System.String string6 = System.String.Format("systemMemorySize: {0}", stringBuilder7) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine(string6) //(String value)
		ulong local34 = 0

		[instruction error - managed method being called is null]

		System.String string7 = System.String.Concat()

		System.Text.StringBuilder stringBuilder9 = stringBuilder.AppendLine(string7) //(String value)
		ulong local39 = 0

		[instruction error - managed method being called is null]

		System.String string8 = System.String.Format("graphicsDeviceType: {0}", stringBuilder9) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder10 = stringBuilder.AppendLine(string8) //(String value)
		ulong local44 = 0

		[instruction error - managed method being called is null]

		System.String string9 = System.String.Concat()

		System.Text.StringBuilder stringBuilder11 = stringBuilder.AppendLine(string9) //(String value)
		ulong local49 = 0

		[instruction error - managed method being called is null]

		System.String string10 = System.String.Format("graphicsDeviceVendorID: {0}", stringBuilder11) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder12 = stringBuilder.AppendLine(string10) //(String value)
		ulong local54 = 0

		[instruction error - managed method being called is null]

		System.String string11 = System.String.Concat()

		System.Text.StringBuilder stringBuilder13 = stringBuilder.AppendLine(string11) //(String value)
		ulong local59 = 0

		[instruction error - managed method being called is null]

		System.String string12 = System.String.Format("graphicsMemorySize: {0}", stringBuilder13) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder14 = stringBuilder.AppendLine(string12) //(String value)
		ulong local64 = 0

		[instruction error - managed method being called is null]

		System.String string13 = System.String.Format("graphicsMultiThreaded: {0}", stringBuilder14) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder15 = stringBuilder.AppendLine(string13) //(String value)
		ulong local69 = 0

		[instruction error - managed method being called is null]

		System.String string14 = System.String.Format("graphicsShaderLevel: {0}", stringBuilder15) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder16 = stringBuilder.AppendLine(string14) //(String value)
		ulong local74 = 0

		[instruction error - managed method being called is null]

		System.String string15 = System.String.Format("maxTextureSize: {0}", stringBuilder16) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder17 = stringBuilder.AppendLine(string15) //(String value)
		ulong local79 = 0

		[instruction error - managed method being called is null]
		ulong local80 = 0

		[instruction error - managed method being called is null]

		if (stringBuilder17 != 2)

		    if (stringBuilder17 != 3)
		    else
		    endif
            

		    if (stringBuilder17 <= 0xBB8)
                goto INSN_183700BC4
            endif
		    string local81 = stringBuilder17 > 0x1770 ? "(WOW)" : "(MJEEEH ok)"

		    INSN_183700BC4:

		    System.String string16 = System.String.Format("CPU Score: {0} {1}", stringBuilder17, "(OMG BAD)") //(String format, Object arg0, Object arg1)

		    System.Text.StringBuilder stringBuilder18 = stringBuilder.AppendLine(string16) //(String value)

		    System.String string17 = stringBuilder.ToString()
		    return string17
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemInfoHelper
	static System.Int32 GetCPUScore()
		ulong local0 = 0

		System.Int32 processorFrequency = UnityEngine.SystemInfo.processorFrequency
		ulong local2 = 0

		System.Int32 processorCount = UnityEngine.SystemInfo.processorCount

		if (processorCount != 2)

		    if (processorCount != 3)
		    else
		    endif
            
		    return processorCount


