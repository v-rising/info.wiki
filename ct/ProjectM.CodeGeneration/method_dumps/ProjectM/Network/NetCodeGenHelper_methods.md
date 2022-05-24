Type: NetCodeGenHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertWriteRangedIntegerCode(ProjectM.CodeGeneration.CodeSegment segment, System.Int32 min, System.Int32 max, System.String valuePath, ProjectM.Network.OverflowHandling overflowHandling)

		System.String string = .ToString()

		System.String string2 = .ToString()

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedIntegerCode()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertReadRangedIntegerCode(ProjectM.CodeGeneration.CodeSegment segment, System.Int32 min, System.Int32 max, System.String valuePath, System.String castToType)

		System.String string = .ToString()

		System.String string2 = .ToString()

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedIntegerCode()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertWriteRangedIntegerCode(ProjectM.CodeGeneration.CodeSegment segment, System.String min, System.String max, System.String valuePath, ProjectM.Network.OverflowHandling overflowHandling)

		if ( == 1)
		    System.String[] local5 = new System.String[9]

		    if ("if (" != 0)

		        if ("if (" == 0)
                    goto INSN_185E75DE4
                endif
		    endif
            
		    local5[0] = "if ("

		    if (valuePath == 0)
                goto INSN_185E75697
            endif

		    if ("if (" == 0)
                goto INSN_185E75E04
            endif

		    INSN_185E75697:
		    local5[1] = valuePath

		    if (" < " == 0)
                goto INSN_185E756DB
            endif

		    if (" < " == 0)
                goto INSN_185E75E24
            endif

		    INSN_185E756DB:
		    local5[2] = " < "

		    if (min == 0)
                goto INSN_185E75711
            endif

		    if (" < " == 0)
                goto INSN_185E75E44
            endif

		    INSN_185E75711:
		    local5[3] = min

		    if (" || " == 0)
                goto INSN_185E75755
            endif

		    if (" || " == 0)
                goto INSN_185E75E64
            endif

		    INSN_185E75755:
		    local5[4] = " || "

		    if (valuePath == 0)
                goto INSN_185E7578B
            endif

		    if (" || " == 0)
                goto INSN_185E75E84
            endif

		    INSN_185E7578B:
		    local5[5] = valuePath

		    if (" > " == 0)
                goto INSN_185E757CF
            endif

		    if (" > " == 0)
                goto INSN_185E75EA4
            endif

		    INSN_185E757CF:
		    local5[6] = " > "

		    if (max == 0)
                goto INSN_185E75805
            endif

		    if (" > " == 0)
                goto INSN_185E75EC4
            endif

		    INSN_185E75805:
		    local5[7] = max

		    if (")" == 0)
                goto INSN_185E75849
            endif

		    if (")" == 0)
                goto INSN_185E75EE4
            endif

		    INSN_185E75849:
		    local5[8] = ")"

		    System.String string = System.String.Concat(local5) //(String[] values)

		    segment.Row(string) //(String row)
		    System.String[] local9 = new System.String[9]

		    if ("    Debug.LogError($"Synced Integer '" == 0)
                goto INSN_185E758CB
            endif

		    if ("    Debug.LogError($"Synced Integer '" == 0)
                goto INSN_185E75F04
            endif

		    INSN_185E758CB:
		    local9[0] = "    Debug.LogError($"Synced Integer '"

		    if (valuePath == 0)
                goto INSN_185E75901
            endif

		    if ("    Debug.LogError($"Synced Integer '" == 0)
                goto INSN_185E75F24
            endif

		    INSN_185E75901:
		    local9[1] = valuePath

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_185E75945
            endif

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_185E75F44
            endif

		    INSN_185E75945:
		    local9[2] = "' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {"

		    if (valuePath == 0)
                goto INSN_185E7597B
            endif

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_185E75F64
            endif

		    INSN_185E7597B:
		    local9[3] = valuePath

		    if ("}, Min: {" == 0)
                goto INSN_185E759BF
            endif

		    if ("}, Min: {" == 0)
                goto INSN_185E75F84
            endif

		    INSN_185E759BF:
		    local9[4] = "}, Min: {"

		    if (min == 0)
                goto INSN_185E759F5
            endif

		    if ("}, Min: {" == 0)
                goto INSN_185E75FA4
            endif

		    INSN_185E759F5:
		    local9[5] = min

		    if ("}, Max: {" == 0)
                goto INSN_185E75A39
            endif

		    if ("}, Max: {" == 0)
                goto INSN_185E75FC4
            endif

		    INSN_185E75A39:
		    local9[6] = "}, Max: {"

		    if (max == 0)
                goto INSN_185E75A6F
            endif

		    if ("}, Max: {" == 0)
                goto INSN_185E75FE4
            endif

		    INSN_185E75A6F:
		    local9[7] = max

		    if ("}");" == 0)
                goto INSN_185E75AB3
            endif

		    if ("}");" == 0)
                goto INSN_185E76004
            endif

		    INSN_185E75AB3:
		    local9[8] = "}");"

		    System.String string2 = System.String.Concat(local9) //(String[] values)

		    segment.Row(string2) //(String row)
		endif
        
		System.String[] local13 = new System.String[11]

		if ("netBuffer.WriteRangedInteger(" == 0)
            goto INSN_185E75B2C
        endif

		if ("netBuffer.WriteRangedInteger(" == 0)
            goto INSN_185E76024
        endif

		INSN_185E75B2C:
		local13[0] = "netBuffer.WriteRangedInteger("

		if (min == 0)
            goto INSN_185E75B62
        endif

		if ("netBuffer.WriteRangedInteger(" == 0)
            goto INSN_185E76044
        endif

		INSN_185E75B62:
		local13[1] = min

		if (", " == 0)
            goto INSN_185E75BA6
        endif

		if (", " == 0)
            goto INSN_185E76064
        endif

		INSN_185E75BA6:
		local13[2] = ", "

		if (max == 0)
            goto INSN_185E75BDC
        endif

		if (", " == 0)
            goto INSN_185E76084
        endif

		INSN_185E75BDC:
		local13[3] = max

		if (", math.clamp(" == 0)
            goto INSN_185E75C20
        endif

		if (", math.clamp(" == 0)
            goto INSN_185E760A4
        endif

		INSN_185E75C20:
		local13[4] = ", math.clamp("

		if (valuePath == 0)
            goto INSN_185E75C56
        endif

		if (", math.clamp(" == 0)
            goto INSN_185E760C4
        endif

		INSN_185E75C56:
		local13[5] = valuePath

		if (", " == 0)
            goto INSN_185E75C9A
        endif

		if (", " == 0)
            goto INSN_185E760E4
        endif

		INSN_185E75C9A:
		local13[6] = ", "

		if (min == 0)
            goto INSN_185E75CD0
        endif

		if (", " == 0)
            goto INSN_185E76104
        endif

		INSN_185E75CD0:
		local13[7] = min

		if (", " == 0)
            goto INSN_185E75D14
        endif

		if (", " == 0)
            goto INSN_185E76124
        endif

		INSN_185E75D14:
		local13[8] = ", "

		if (max == 0)
            goto INSN_185E75D4A
        endif

		if (", " == 0)
            goto INSN_185E76144
        endif

		INSN_185E75D4A:
		local13[9] = max

		if ("));" == 0)
            goto INSN_185E75D8E
        endif

		if ("));" == 0)
            goto INSN_185E76164
        endif

		INSN_185E75D8E:
		local13[10] = "));"

		System.String string3 = System.String.Concat(local13) //(String[] values)

		segment.Row(string3) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_185E75DE4:

		INSN_185E75E04:

		INSN_185E75E24:

		INSN_185E75E44:

		INSN_185E75E64:

		INSN_185E75E84:

		INSN_185E75EA4:

		INSN_185E75EC4:

		INSN_185E75EE4:

		INSN_185E75F04:

		INSN_185E75F24:

		INSN_185E75F44:

		INSN_185E75F64:

		INSN_185E75F84:

		INSN_185E75FA4:

		INSN_185E75FC4:

		INSN_185E75FE4:

		INSN_185E76004:

		INSN_185E76024:

		INSN_185E76044:

		INSN_185E76064:

		INSN_185E76084:

		INSN_185E760A4:

		INSN_185E760C4:

		INSN_185E760E4:

		INSN_185E76104:

		INSN_185E76124:

		INSN_185E76144:

		INSN_185E76164:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertReadRangedIntegerCode(ProjectM.CodeGeneration.CodeSegment segment, System.String min, System.String max, System.String valuePath, System.String castToType)

		[instruction error - managed method being called is null]

		if (" = (" == 0)
		    System.String[] local6 = new System.String[8]

		    if (valuePath != 0)

		        if (local6 == 0)
                    goto INSN_185E74461
                endif
		    endif
            
		    local6[0] = valuePath

		    if (" = (" == 0)
                goto INSN_185E74121
            endif

		    if (" = (" == 0)
                goto INSN_185E74481
            endif

		    INSN_185E74121:
		    local6[1] = " = ("

		    if (constant9 == 0)
                goto INSN_185E74157
            endif

		    if (" = (" == 0)
                goto INSN_185E744A1
            endif

		    INSN_185E74157:
		    local6[2] = constant9

		    if (")netBuffer.ReadRangedInteger(" == 0)
                goto INSN_185E7419B
            endif

		    if (")netBuffer.ReadRangedInteger(" == 0)
                goto INSN_185E744C1
            endif

		    INSN_185E7419B:
		    local6[3] = ")netBuffer.ReadRangedInteger("

		    if (min == 0)
                goto INSN_185E741D1
            endif

		    if (")netBuffer.ReadRangedInteger(" == 0)
                goto INSN_185E744E1
            endif

		    INSN_185E741D1:
		    local6[4] = min

		    if (", " == 0)
                goto INSN_185E74215
            endif

		    if (", " == 0)
                goto INSN_185E74501
            endif

		    INSN_185E74215:
		    local6[5] = ", "

		    if (max == 0)
                goto INSN_185E7424B
            endif

		    if (", " == 0)
                goto INSN_185E74521
            endif

		    INSN_185E7424B:
		    local6[6] = max

		    if (");" == 0)
                goto INSN_185E7428F
            endif

		    if (");" == 0)
                goto INSN_185E74541
            endif

		    INSN_185E7428F:
		else
		    System.String[] local7 = new System.String[6]

		    if (valuePath != 0)

		        if (local7 == 0)
                    goto INSN_185E74561
                endif
		    endif
            
		    local7[0] = valuePath

		    if (" = netBuffer.ReadRangedInteger(" == 0)
                goto INSN_185E74319
            endif

		    if (" = netBuffer.ReadRangedInteger(" == 0)
                goto INSN_185E74581
            endif

		    INSN_185E74319:
		    local7[1] = " = netBuffer.ReadRangedInteger("

		    if (min == 0)
                goto INSN_185E7434F
            endif

		    if (" = netBuffer.ReadRangedInteger(" == 0)
                goto INSN_185E745A1
            endif

		    INSN_185E7434F:
		    local7[2] = min

		    if (", " == 0)
                goto INSN_185E74393
            endif

		    if (", " == 0)
                goto INSN_185E745C1
            endif

		    INSN_185E74393:
		    local7[3] = ", "

		    if (max == 0)
                goto INSN_185E743C9
            endif

		    if (", " == 0)
                goto INSN_185E745E1
            endif

		    INSN_185E743C9:
		    local7[4] = max

		    if (");" == 0)
                goto INSN_185E7440D
            endif

		    if (");" == 0)
                goto INSN_185E74601
            endif

		    INSN_185E7440D:
		endif
        
		local7[5] = ");"

		System.String string = System.String.Concat(local7) //(String[] values)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_185E74461:

		INSN_185E74481:

		INSN_185E744A1:

		INSN_185E744C1:

		INSN_185E744E1:

		INSN_185E74501:

		INSN_185E74521:

		INSN_185E74541:

		INSN_185E74561:

		INSN_185E74581:

		INSN_185E745A1:

		INSN_185E745C1:

		INSN_185E745E1:

		INSN_185E74601:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertWriteRangedFloatCode(ProjectM.CodeGeneration.CodeSegment segment, System.Single min, System.Single max, System.Int32 decimals, System.String valuePath, ProjectM.Network.OverflowHandling overflowHandling)

		System.String string = .ToString("G17") //(String format)

		System.String string2 = System.String.Concat(string, "f") //(String str0, String str1)

		System.String string3 = .ToString("G17") //(String format)

		System.String string4 = System.String.Concat(string3, "f") //(String str0, String str1)

		System.String string5 = .ToString()

		ProjectM.Network.NetCodeGenHelper.InsertWriteRangedFloatCode()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertReadRangedFloatCode(ProjectM.CodeGeneration.CodeSegment segment, System.Single min, System.Single max, System.Int32 decimals, System.String valuePath)

		System.String string = .ToString("G17") //(String format)

		System.String string2 = System.String.Concat(string, "f") //(String str0, String str1)

		System.String string3 = .ToString("G17") //(String format)

		System.String string4 = System.String.Concat(string3, "f") //(String str0, String str1)

		System.String string5 = .ToString()

		ProjectM.Network.NetCodeGenHelper.InsertReadRangedFloatCode()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertWriteRangedFloatCode(ProjectM.CodeGeneration.CodeSegment segment, System.String min, System.String max, System.String decimals, System.String valuePath, ProjectM.Network.OverflowHandling overflowHandling)

		if ( == 1)
		    System.String[] local6 = new System.String[9]

		    if ("if (" != 0)

		        if ("if (" == 0)
                    goto INSN_185E74FE2
                endif
		    endif
            
		    local6[0] = "if ("

		    if (constant19 == 0)
                goto INSN_185E7481A
            endif

		    if ("if (" == 0)
                goto INSN_185E75002
            endif

		    INSN_185E7481A:
		    local6[1] = constant19

		    if (" < " == 0)
                goto INSN_185E7485E
            endif

		    if (" < " == 0)
                goto INSN_185E75022
            endif

		    INSN_185E7485E:
		    local6[2] = " < "

		    if (min == 0)
                goto INSN_185E74894
            endif

		    if (" < " == 0)
                goto INSN_185E75042
            endif

		    INSN_185E74894:
		    local6[3] = min

		    if (" || " == 0)
                goto INSN_185E748D8
            endif

		    if (" || " == 0)
                goto INSN_185E75062
            endif

		    INSN_185E748D8:
		    local6[4] = " || "

		    if (constant19 == 0)
                goto INSN_185E7490E
            endif

		    if (" || " == 0)
                goto INSN_185E75082
            endif

		    INSN_185E7490E:
		    local6[5] = constant19

		    if (" > " == 0)
                goto INSN_185E74952
            endif

		    if (" > " == 0)
                goto INSN_185E750A2
            endif

		    INSN_185E74952:
		    local6[6] = " > "

		    if (max == 0)
                goto INSN_185E74988
            endif

		    if (" > " == 0)
                goto INSN_185E750C2
            endif

		    INSN_185E74988:
		    local6[7] = max

		    if (")" == 0)
                goto INSN_185E749CC
            endif

		    if (")" == 0)
                goto INSN_185E750E2
            endif

		    INSN_185E749CC:
		    local6[8] = ")"

		    System.String string = System.String.Concat(local6) //(String[] values)

		    segment.Row(string) //(String row)
		    System.String[] local10 = new System.String[9]

		    if ("    Debug.LogError($"Synced Float '" == 0)
                goto INSN_185E74A4E
            endif

		    if ("    Debug.LogError($"Synced Float '" == 0)
                goto INSN_185E75102
            endif

		    INSN_185E74A4E:
		    local10[0] = "    Debug.LogError($"Synced Float '"

		    if (constant19 == 0)
                goto INSN_185E74A84
            endif

		    if ("    Debug.LogError($"Synced Float '" == 0)
                goto INSN_185E75122
            endif

		    INSN_185E74A84:
		    local10[1] = constant19

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_185E74AC8
            endif

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_185E75142
            endif

		    INSN_185E74AC8:
		    local10[2] = "' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {"

		    if (constant19 == 0)
                goto INSN_185E74AFE
            endif

		    if ("' out of range. PrefabGuid: {data.PrefabGUID.GuidHash} Value: {" == 0)
                goto INSN_185E75162
            endif

		    INSN_185E74AFE:
		    local10[3] = constant19

		    if ("}, Min: {" == 0)
                goto INSN_185E74B42
            endif

		    if ("}, Min: {" == 0)
                goto INSN_185E75182
            endif

		    INSN_185E74B42:
		    local10[4] = "}, Min: {"

		    if (min == 0)
                goto INSN_185E74B78
            endif

		    if ("}, Min: {" == 0)
                goto INSN_185E751A2
            endif

		    INSN_185E74B78:
		    local10[5] = min

		    if ("}, Max: {" == 0)
                goto INSN_185E74BBC
            endif

		    if ("}, Max: {" == 0)
                goto INSN_185E751C2
            endif

		    INSN_185E74BBC:
		    local10[6] = "}, Max: {"

		    if (max == 0)
                goto INSN_185E74BF2
            endif

		    if ("}, Max: {" == 0)
                goto INSN_185E751E2
            endif

		    INSN_185E74BF2:
		    local10[7] = max

		    if ("}");" == 0)
                goto INSN_185E74C36
            endif

		    if ("}");" == 0)
                goto INSN_185E75202
            endif

		    INSN_185E74C36:
		    local10[8] = "}");"

		    System.String string2 = System.String.Concat(local10) //(String[] values)

		    segment.Row(string2) //(String row)
		endif
        
		System.String[] local14 = new System.String[13]

		if ("NetworkSync.WriteRangedFloat(ref netBuffer, math.clamp(" == 0)
            goto INSN_185E74CAF
        endif

		if ("NetworkSync.WriteRangedFloat(ref netBuffer, math.clamp(" == 0)
            goto INSN_185E75222
        endif

		INSN_185E74CAF:
		local14[0] = "NetworkSync.WriteRangedFloat(ref netBuffer, math.clamp("

		if (constant19 == 0)
            goto INSN_185E74CE5
        endif

		if ("NetworkSync.WriteRangedFloat(ref netBuffer, math.clamp(" == 0)
            goto INSN_185E75242
        endif

		INSN_185E74CE5:
		local14[1] = constant19

		if (", " == 0)
            goto INSN_185E74D29
        endif

		if (", " == 0)
            goto INSN_185E75262
        endif

		INSN_185E74D29:
		local14[2] = ", "

		if (min == 0)
            goto INSN_185E74D5F
        endif

		if (", " == 0)
            goto INSN_185E75282
        endif

		INSN_185E74D5F:
		local14[3] = min

		if (", " == 0)
            goto INSN_185E74DA3
        endif

		if (", " == 0)
            goto INSN_185E752A2
        endif

		INSN_185E74DA3:
		local14[4] = ", "

		if (max == 0)
            goto INSN_185E74DD9
        endif

		if (", " == 0)
            goto INSN_185E752C2
        endif

		INSN_185E74DD9:
		local14[5] = max

		if ("), " == 0)
            goto INSN_185E74E1D
        endif

		if ("), " == 0)
            goto INSN_185E752E2
        endif

		INSN_185E74E1D:
		local14[6] = "), "

		if (min == 0)
            goto INSN_185E74E53
        endif

		if ("), " == 0)
            goto INSN_185E75302
        endif

		INSN_185E74E53:
		local14[7] = min

		if (", " == 0)
            goto INSN_185E74E97
        endif

		if (", " == 0)
            goto INSN_185E75322
        endif

		INSN_185E74E97:
		local14[8] = ", "

		if (max == 0)
            goto INSN_185E74ECD
        endif

		if (", " == 0)
            goto INSN_185E75342
        endif

		INSN_185E74ECD:
		local14[9] = max

		if (", " == 0)
            goto INSN_185E74F11
        endif

		if (", " == 0)
            goto INSN_185E75362
        endif

		INSN_185E74F11:
		local14[10] = ", "

		if (decimals == 0)
            goto INSN_185E74F47
        endif

		if (", " == 0)
            goto INSN_185E75382
        endif

		INSN_185E74F47:
		local14[11] = decimals

		if (");" == 0)
            goto INSN_185E74F8B
        endif

		if (");" == 0)
            goto INSN_185E753A2
        endif

		INSN_185E74F8B:
		local14[12] = ");"

		System.String string3 = System.String.Concat(local14) //(String[] values)

		segment.Row(string3) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_185E74FE2:

		INSN_185E75002:

		INSN_185E75022:

		INSN_185E75042:

		INSN_185E75062:

		INSN_185E75082:

		INSN_185E750A2:

		INSN_185E750C2:

		INSN_185E750E2:

		INSN_185E75102:

		INSN_185E75122:

		INSN_185E75142:

		INSN_185E75162:

		INSN_185E75182:

		INSN_185E751A2:

		INSN_185E751C2:

		INSN_185E751E2:

		INSN_185E75202:

		INSN_185E75222:

		INSN_185E75242:

		INSN_185E75262:

		INSN_185E75282:

		INSN_185E752A2:

		INSN_185E752C2:

		INSN_185E752E2:

		INSN_185E75302:

		INSN_185E75322:

		INSN_185E75342:

		INSN_185E75362:

		INSN_185E75382:

		INSN_185E753A2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetCodeGenHelper
	static System.Void InsertReadRangedFloatCode(ProjectM.CodeGeneration.CodeSegment segment, System.String min, System.String max, System.String decimals, System.String valuePath)
		System.String[] local5 = new System.String[8]

		if (constant10 != 0)

		    if (local5 == 0)
                goto INSN_185E73F09
            endif
		endif
        
		local5[0] = constant10

		if (" = NetworkSync.ReadRangedFloat(ref netBuffer, " == 0)
            goto INSN_185E73D47
        endif

		if (" = NetworkSync.ReadRangedFloat(ref netBuffer, " == 0)
            goto INSN_185E73F29
        endif

		INSN_185E73D47:
		local5[1] = " = NetworkSync.ReadRangedFloat(ref netBuffer, "

		if (min == 0)
            goto INSN_185E73D7D
        endif

		if (" = NetworkSync.ReadRangedFloat(ref netBuffer, " == 0)
            goto INSN_185E73F49
        endif

		INSN_185E73D7D:
		local5[2] = min

		if (", " == 0)
            goto INSN_185E73DC1
        endif

		if (", " == 0)
            goto INSN_185E73F69
        endif

		INSN_185E73DC1:
		local5[3] = ", "

		if (max == 0)
            goto INSN_185E73DF7
        endif

		if (", " == 0)
            goto INSN_185E73F89
        endif

		INSN_185E73DF7:
		local5[4] = max

		if (", " == 0)
            goto INSN_185E73E3B
        endif

		if (", " == 0)
            goto INSN_185E73FA9
        endif

		INSN_185E73E3B:
		local5[5] = ", "

		if (decimals == 0)
            goto INSN_185E73E71
        endif

		if (", " == 0)
            goto INSN_185E73FC9
        endif

		INSN_185E73E71:
		local5[6] = decimals

		if (");" == 0)
            goto INSN_185E73EB5
        endif

		if (");" == 0)
            goto INSN_185E73FE9
        endif

		INSN_185E73EB5:
		local5[7] = ");"

		System.String string = System.String.Concat(local5) //(String[] values)

		segment.Row(string) //(String row)
		return
		throw new System.NullReferenceException()

		INSN_185E73F09:

		INSN_185E73F29:

		INSN_185E73F49:

		INSN_185E73F69:

		INSN_185E73F89:

		INSN_185E73FA9:

		INSN_185E73FC9:

		INSN_185E73FE9:


