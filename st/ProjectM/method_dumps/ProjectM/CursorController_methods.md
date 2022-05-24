Type: CursorController


	Generated Pseudocode:

	Declaring Type: ProjectM.CursorController
	static System.Int64 SetCursorPos(System.Int32 x, System.Int32 y)
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.CursorController
	static System.Boolean GetCursorPos(ProjectM.CursorController/CursorPosition& lpPoint)
		System.Boolean local9 = constant5 != 0
		return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.CursorController
	static ProjectM.CursorType get_CursorType()
		ProjectM.CursorType _CursorType = ProjectM.CursorController._CursorType
		return _CursorType



	Generated Pseudocode:

	Declaring Type: ProjectM.CursorController
	static System.Void Set(ProjectM.CursorType type)
		System.Int32 local1 = type.value__
		ulong local2 = 0

		if (local1 == 3)
		    ProjectM.CursorController/CursorPosition _LockCursorPosition = ProjectM.CursorController._LockCursorPosition
		      = .
		    System.Int32 local16 = _LockCursorPosition.X
		endif
        
		ProjectM.CursorController._CursorType = local1

		if (constant23 == 0)
            goto INSN_184B8038D
        endif

		if (constant23 == 0)
            goto INSN_184B80357
        endif

		if (constant23 == 0)
            goto INSN_184B80347
        endif

		if (constant23 == 1)
            goto INSN_184B80339
        endif
		System.Int64 local18 = 1

		UnityEngine.Cursor.visible = local18
		ulong local20 = 0

		UnityEngine.Cursor.lockState = local20
		ProjectM.CursorController._WasLocked = local2
		ProjectM.CursorData[] _CursorDatas = ProjectM.CursorController._CursorDatas

		if (_CursorDatas == 0)
            goto INSN_184B803B0
        endif
		System.Int32 length = _CursorDatas.Length

		if (local2 >= length)
            goto INSN_184B803B0
        endif
		ProjectM.CursorData cursorData = _CursorDatas[local2]
		ProjectM.CursorType _CursorType = ProjectM.CursorController._CursorType

		if (cursorData.CursorType == _CursorType)
            goto INSN_184B80306
        endif
		local2 += 1

		INSN_184B80306:
		UnityEngine.Texture2D texture = cursorData.Texture

		UnityEngine.Cursor.SetCursor()
		return

		INSN_184B80339:
		ulong local30 = 0

		UnityEngine.Cursor.visible = local30

		INSN_184B80347:
		ulong local33 = 0

		UnityEngine.Cursor.visible = local33

		INSN_184B80357:
		ulong local36 = 0

		UnityEngine.Cursor.visible = local36
		System.Int32 2 = 2

		UnityEngine.Cursor.lockState = 2
		. = 1
		return

		INSN_184B8038D:
		ulong local39 = 0

		UnityEngine.Cursor.visible = local39
		ulong local40 = 0

		UnityEngine.Cursor.lockState = local40
		ProjectM.CursorController._WasLocked = constant37

		INSN_184B803B0:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CursorController
	static System.Void Register(ProjectM.CursorData[] cursorDatas)
		 += 8
		ProjectM.CursorController._CursorType = cursorDatas


