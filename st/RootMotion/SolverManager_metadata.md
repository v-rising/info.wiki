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
		File Offset 0x0387FD10
		Ram Offset 0x183880910
		Virtual Method Slot: 65535

	Method: InitiateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 4

	Method: UpdateSolver:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

	Method: FixTransforms:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

	Method: OnDisable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03880090
		Ram Offset 0x183880c90
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387FFF0
		Ram Offset 0x183880bf0
		Virtual Method Slot: 65535

	Method: get_animatePhysics:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03880170
		Ram Offset 0x183880d70
		Virtual Method Slot: 65535

	Method: Initiate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387FFF0
		Ram Offset 0x183880bf0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03880130
		Ram Offset 0x183880d30
		Virtual Method Slot: 65535

	Method: FindAnimatorRecursive:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387FDA0
		Ram Offset 0x1838809a0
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
		File Offset 0x03880250
		Ram Offset 0x183880e50
		Virtual Method Slot: 65535

	Method: FixedUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387FFA0
		Ram Offset 0x183880ba0
		Virtual Method Slot: 65535

	Method: LateUpdate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03880040
		Ram Offset 0x183880c40
		Virtual Method Slot: 65535

	Method: UpdateSolverExternal:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x038800F0
		Ram Offset 0x183880cf0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB6450
		Ram Offset 0x181cb7050
		Virtual Method Slot: 65535
