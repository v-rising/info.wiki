Type: RootMotion.SolverManager:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: fixTransforms
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: animator
		Type: UnityEngine.Animator
		Offset in Defining Type: 0x20
		Has Default: False

	Field: legacy
		Type: UnityEngine.Animation
		Offset in Defining Type: 0x28
		Has Default: False

	Field: updateFrame
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: componentInitiated
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Field: skipSolverUpdate
		Type: System.Boolean
		Offset in Defining Type: 0x32
		Has Default: False

	Method: Disable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF5A00
		Ram Offset 0x184ff6c00
		Virtual Method Slot: 65535

	Method: InitiateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 4

	Method: UpdateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

	Method: FixTransforms:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF5D80
		Ram Offset 0x184ff6f80
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF5CE0
		Ram Offset 0x184ff6ee0
		Virtual Method Slot: 65535

	Method: get_animatePhysics:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04FF5E60
		Ram Offset 0x184ff7060
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF5CE0
		Ram Offset 0x184ff6ee0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF5E20
		Ram Offset 0x184ff7020
		Virtual Method Slot: 65535

	Method: FindAnimatorRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF5A90
		Ram Offset 0x184ff6c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: findInChildren
			Type: System.Boolean
			Default Value: 
	Method: get_isAnimated:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04FF5F40
		Ram Offset 0x184ff7140
		Virtual Method Slot: 65535

	Method: FixedUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF5C90
		Ram Offset 0x184ff6e90
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF5D30
		Ram Offset 0x184ff6f30
		Virtual Method Slot: 65535

	Method: UpdateSolverExternal:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF5DE0
		Ram Offset 0x184ff6fe0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E25780
		Ram Offset 0x181e26980
		Virtual Method Slot: 65535
