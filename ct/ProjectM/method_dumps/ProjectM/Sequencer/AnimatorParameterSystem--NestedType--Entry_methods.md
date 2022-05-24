Type: Entry


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterSystem/Entry
	System.String ToString()
		System.Object[] local1 = new System.Object[6]
		Unity.Collections.FixedString64 parameterName = this.ParameterName
		  = this.
		System.Byte byte0014 = this.ParameterName.bytes.offset0016.byte0014
		System.Byte byte00142 = this.ParameterName.bytes.offset0032.byte0014

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_181B5A276
            endif
		endif
        
		local1[0] = local1
		ProjectM.Sequencer.AnimatorParameterTypeEnum parameterType = this.ParameterType

		if (parameterType == 0)
            goto INSN_181B5A0E8
        endif

		if (parameterType == 0)
            goto INSN_181B5A296
        endif

		INSN_181B5A0E8:
		local1[1] = parameterType
		System.Single parameterFloat = this.ParameterFloat

		if (parameterType == 0)
            goto INSN_181B5A143
        endif

		if (parameterType == 0)
            goto INSN_181B5A2B6
        endif

		INSN_181B5A143:
		local1[2] = parameterType
		System.Int32 parameterInt = this.ParameterInt

		if (parameterInt == 0)
            goto INSN_181B5A194
        endif

		if (parameterInt == 0)
            goto INSN_181B5A2D6
        endif

		INSN_181B5A194:
		local1[3] = parameterInt
		System.Boolean parameterBool = this.ParameterBool

		if (parameterBool == False)
            goto INSN_181B5A1EC
        endif

		if (parameterBool == False)
            goto INSN_181B5A2F6
        endif

		INSN_181B5A1EC:
		local1[4] = parameterBool
		System.Int32 importance = this.Importance

		if (importance == 0)
            goto INSN_181B5A23D
        endif

		if (importance == 0)
            goto INSN_181B5A316
        endif

		INSN_181B5A23D:
		local1[5] = importance

		System.String string = System.String.Format("[{0}] {1}, f:{2} i:{3} b:{4} | {5}", local1) //(String format, Object[] args)
		return string
		throw new System.NullReferenceException()

		INSN_181B5A276:

		INSN_181B5A296:

		INSN_181B5A2B6:

		INSN_181B5A2D6:

		INSN_181B5A2F6:

		INSN_181B5A316:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.AnimatorParameterSystem/Entry
	System.Int32 CompareTo(ProjectM.Sequencer.AnimatorParameterSystem/Entry other)
		System.Int32 importance = this.Importance

		System.Int32 int32 = .CompareTo(importance) //(Int32 value)
		return int32


