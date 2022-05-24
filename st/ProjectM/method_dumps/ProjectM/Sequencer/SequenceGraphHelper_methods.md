Type: SequenceGraphHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphHelper
	static System.String SocketTypeToShortString(Stunlock.Sequencer.BlackboardRegisterType type)
		System.Int32 local1 = type.value__

		if (local1 <= 13)
		     += constant19
		    return "-"
		    return "f1"
		    return "f2"
		    return "f3"
		    return "f4"
		    return "i1"
		    return "i2"
		    return "i3"
		    return "i4"
		    return "q"
		    return "entity"
		    return "bool"
		    return "bone"
		    return "d1"
		endif
        
		return "?"
		 += 87
		 += 100
		 += 113
		 += 126
		 += 139
		 += 152
		 += 165
		 += 178
		 += 191
		 += 204
		 += 217
		 += 230
		 += 204



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphHelper
	static System.String SocketTypeHelpString(Stunlock.Sequencer.BlackboardRegisterType socketType)

		if (constant15 <= 12)
		     += constant17
		    return "A single Float value."
		    return "A float2/Vector2 (x, y) value."
		    return "A float3/Vector3 (x, y, z) value."
		    return "A float4/Vector4 (x, y, z, w) value."
		    return "A single Integer value."
		    return "A int2/Vector2Int (x, y) value."
		    return "A int2/Vector2Int (x, y, z) value."
		    return "A int2/Vector2Int (x, y, z, w) value."
		    return "HybridBoneEnum value."
		    return "A single Double value :)."
		endif
        

		System.String string = System.String.Concat("A int2/Vector2Int (x, y, z) value.", "
        
        No help text found for this type.") //(String str0, String str1)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphHelper
	static System.String NodeTypeToName(ProjectM.Sequencer.GraphFunction type)

		if (constant5 != 0)

		    System.String string = ProjectM.Sequencer.SequenceGraphHelper.ConvertCamelCase("ERROR - None!", True) //(String text, Boolean preserveAcronyms)
		    return string
		endif
        
		return "ERROR - None!"
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphHelper
	static System.String ConvertCamelCase(System.String text, System.Boolean preserveAcronyms)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		if (String == 0)
		    System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		    stringBuilder..ctor(local2) //(Int32 capacity)
		    ulong local7 = 0

		    System.Char chars = text.Chars

		    System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(chars) //(Char value)

		    if (1 < text.m_stringLength)

		        System.Char chars2 = text.Chars

		        System.Boolean isUpper = System.Char.IsUpper(chars2) //(Char c)

		        if (isUpper != False)

		            System.Char chars3 = text.Chars

		            if (chars3 != constant17)

		                System.Char chars4 = text.Chars

		                System.Boolean isUpper2 = System.Char.IsUpper(chars4) //(Char c)

		                if (isUpper2 == False)
                            goto INSN_184CC1C2A
                        endif
		            endif
                    

		            if (preserveAcronyms == False)
                        goto INSN_184CC1C3A
                    endif

		            System.Char chars5 = text.Chars
		            ulong local23 = 0

		            System.Boolean isUpper3 = System.Char.IsUpper(chars5) //(Char c)

		            if (isUpper3 == False)
                        goto INSN_184CC1C3A
                    endif
		            System.Int32 m_stringLength = text.m_stringLength

		            if (1 >= m_stringLength)
                        goto INSN_184CC1C3A
                    endif

		            System.Char chars6 = text.Chars
		            chars2 = chars6

		            System.Boolean isUpper4 = System.Char.IsUpper(chars2) //(Char c)

		            if (isUpper4 != False)
                        goto INSN_184CC1C3A
                    endif

		            INSN_184CC1C2A:

		            System.Text.StringBuilder stringBuilder3 = stringBuilder.Append({'32' (constant value of type System.Char)}) //(Char value)
		        endif
                

		        System.Char chars7 = text.Chars

		        System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(chars7) //(Char value)
		         += 1
		    endif
            

		    stringBuilder.GetObjectData()
		    return constant38
		endif
        
		System.String empty = System.String.Empty
		return empty
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceGraphHelper
	static UnityEngine.Color GetColorByType(Stunlock.Sequencer.BlackboardRegisterType socketType)

		if (il2cppMethodInfo <= 12)
		    il2cppMethodInfo += constant2

		    UnityEngine.Color green = UnityEngine.Color.green

		    UnityEngine.Color white = UnityEngine.Color.white

		    UnityEngine.Color color = UnityEngine.Color.Lerp()

		    UnityEngine.Color green2 = UnityEngine.Color.green

		    UnityEngine.Color white2 = UnityEngine.Color.white

		    UnityEngine.Color color2 = UnityEngine.Color.Lerp()

		    UnityEngine.Color green3 = UnityEngine.Color.green

		    UnityEngine.Color white3 = UnityEngine.Color.white

		    UnityEngine.Color green4 = UnityEngine.Color.green

		    UnityEngine.Color white4 = UnityEngine.Color.white

		    UnityEngine.Color yellow = UnityEngine.Color.yellow

		    UnityEngine.Color white5 = UnityEngine.Color.white

		    UnityEngine.Color yellow2 = UnityEngine.Color.yellow

		    UnityEngine.Color yellow3 = UnityEngine.Color.yellow

		    UnityEngine.Color yellow4 = UnityEngine.Color.yellow

		    UnityEngine.Color magenta = UnityEngine.Color.magenta

		    UnityEngine.Color cyan = UnityEngine.Color.cyan

		    UnityEngine.Color blue = UnityEngine.Color.blue

		    UnityEngine.Color red = UnityEngine.Color.red
		endif
        

		UnityEngine.Color white6 = UnityEngine.Color.white
		socketType.value__ = constant15
		return socketType


