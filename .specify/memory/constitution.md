<!--
SYNC IMPACT REPORT
==================
Version Change: INITIAL → 1.0.0
Modified Principles: N/A (Initial creation)
Added Sections:
  - Core Principles (5 principles)
  - WPF & Performance Standards
  - Development Workflow & Quality Gates
  - Governance
Templates Status:
  ✅ plan-template.md - Constitution Check section aligned
  ✅ spec-template.md - User Scenarios & Testing requirements aligned
  ✅ tasks-template.md - Task categorization reflects quality/testing/UX principles
Follow-up TODOs: None
Rationale for version 1.0.0: Initial constitution establishing foundational governance
  for semi-wafer-map WPF control project.
-->

# Semi-Wafer-Map Constitution

## Core Principles

### I. Code Quality & Maintainability (NON-NEGOTIABLE)
**All code MUST be:**
- Self-documenting with clear naming conventions (PascalCase for public members, 
  camelCase for private/local, descriptive names over brevity)
- Covered by XML documentation comments for all public APIs
- Free of compiler warnings and code analysis violations (treat warnings as errors)
- Adherent to SOLID principles: Single responsibility, dependency injection preferred
- Reviewed for code smells before commit: no magic numbers, no deep nesting (max 3 levels),
  no methods exceeding 50 lines without compelling justification

**Rationale**: WPF controls are often reused and extended. Poor quality code creates 
technical debt that compounds rapidly in UI frameworks where visual bugs are costly 
to debug.

### II. Test-First Development (NON-NEGOTIABLE)
**Testing discipline MUST follow:**
- Unit tests written BEFORE implementation (Red-Green-Refactor cycle)
- Minimum 80% code coverage for business logic and ViewModel layers
- UI automation tests for critical user interaction paths using FlaUI or similar
- Visual regression tests for rendering changes (screenshot comparisons where applicable)
- Performance benchmarks for rendering-heavy operations (see Principle V)
- All tests MUST pass before any PR can be merged

**Test categories required:**
- Unit: ViewModel logic, data transformations, business rules
- Integration: Data binding contracts, command execution flows
- UI: User interaction sequences, navigation, visual states
- Performance: Rendering frame rates, memory usage under load

**Rationale**: WPF's binding and event-driven nature makes untested code fragile. 
Test-first ensures contracts are defined before complexity is introduced, catching 
binding errors and UI regressions early.

### III. User Experience Consistency
**All UI elements MUST:**
- Follow Microsoft Fluent Design principles for WPF where applicable
- Support both light and dark themes via resource dictionaries
- Implement keyboard navigation with logical tab ordering
- Provide accessible names and automation IDs for screen readers (AutomationProperties)
- Display loading states for operations exceeding 200ms
- Show clear error messages with actionable guidance (no generic "Error occurred")
- Maintain consistent spacing, typography, and color usage per design system

**Interaction requirements:**
- Hover feedback within 16ms (one frame at 60fps)
- Click/touch targets minimum 44x44 pixels
- Zoom/pan gestures smooth at 60fps minimum
- No UI blocking operations (use async/await, background workers)

**Rationale**: Wafer map visualization is data-intensive and user-critical. Inconsistent 
UX erodes trust in the tool's accuracy and creates training overhead for operators.

### IV. Performance & Responsiveness (NON-NEGOTIABLE)
**Performance gates MUST be met:**
- Initial control load: <300ms for typical dataset (1000 data points)
- Render frame rate: ≥60fps during pan/zoom operations
- Memory usage: <100MB for dataset up to 10,000 wafer sites
- No UI thread blocking: All I/O and heavy computation on background threads
- Virtualization MUST be used for large collections (VirtualizingStackPanel, etc.)
- Profiling required for any rendering code changes (use Visual Studio Profiler)

**Optimization priorities:**
1. Rendering pipeline efficiency (minimize layout passes, use cached brushes)
2. Data structure selection (spatial indexing for wafer site lookup)
3. Event handler overhead (debounce high-frequency events like MouseMove)
4. Dependency property change notifications (batch updates where possible)

**Rationale**: Semiconductor manufacturing requires real-time feedback on wafer defects. 
Laggy visualizations delay critical decisions and reduce operator productivity.

### V. WPF Best Practices & Patterns
**Architecture MUST follow:**
- MVVM pattern: strict separation of View, ViewModel, Model
- No code-behind logic beyond view initialization and UI-specific event wiring
- Commands for all user actions (ICommand implementations)
- Dependency Injection for ViewModels and services (use DI container like Microsoft.Extensions.DependencyInjection)
- Attached behaviors for reusable UI interactions (avoid duplication in code-behind)

**Data binding requirements:**
- OneWay bindings for read-only data (performance optimization)
- UpdateSourceTrigger explicit where default (LostFocus) is insufficient
- INotifyPropertyChanged implementation via helper (e.g., CallerMemberName attribute)
- Validation rules for user input with IDataErrorInfo or ValidationRules

**Resource management:**
- Dispose IDisposable resources (event subscriptions, timers, COM interop)
- Weak event patterns for long-lived event sources
- Static resource dictionaries shared across control instances
- Freezable resources frozen where possible (Brushes, Transforms)

**Rationale**: WPF's flexibility allows poor patterns to proliferate. Enforcing MVVM 
and explicit patterns prevents architecture drift and ensures testability.

## WPF & Performance Standards

**Technology Stack:**
- Target Framework: .NET 6.0 or later (for performance improvements and C# 10+ features)
- UI Framework: WPF (Windows Presentation Foundation)
- Testing: xUnit or NUnit for unit tests, FlaUI for UI automation
- Performance: BenchmarkDotNet for micro-benchmarks, Visual Studio Profiler for rendering

**Control Packaging:**
- User control MUST be distributed as NuGet package
- Semantic versioning (MAJOR.MINOR.PATCH) required
- Sample application included demonstrating all features
- Documentation site generated from XML comments (DocFX or similar)

**Performance Monitoring:**
- Automated performance regression tests in CI/CD pipeline
- Rendering frame rate telemetry in debug builds (via Diagnostics.Stopwatch)
- Memory leak detection via heap snapshots in long-running test scenarios

## Development Workflow & Quality Gates

**Pre-Commit Gates:**
1. Code compiles with zero warnings (TreatWarningsAsErrors enabled)
2. All unit tests pass locally
3. Code analysis rules satisfied (StyleCop, Roslyn analyzers)
4. Formatting consistent (EditorConfig enforced via .editorconfig file)

**Pull Request Requirements:**
1. Peer review by at least one team member
2. CI build passes (compile + test + analysis)
3. Code coverage maintained or improved (no decrease >2%)
4. Performance benchmarks show no regression >5% without justification
5. Documentation updated for public API changes
6. Changelog entry added (keep-a-changelog format)

**Branching Strategy:**
- `main` branch is stable and release-ready
- Feature branches: `feature/<issue-number>-<short-description>`
- Bugfix branches: `bugfix/<issue-number>-<short-description>`
- Release branches: `release/<version>` for final stabilization

**Review Focus Areas:**
- Adherence to Core Principles (I-V)
- Test coverage and quality
- Performance impact (require profiler data for rendering changes)
- Accessibility compliance (test with screen reader)
- Breaking changes clearly documented and justified

## Governance

**Constitution Authority:**
This constitution supersedes all other development practices and coding standards. 
Any conflict between this document and other guidelines MUST be resolved in favor 
of the constitution.

**Amendment Process:**
1. Propose amendment via issue with rationale and impact analysis
2. Team discussion and approval (simple majority)
3. Update constitution with version bump following semantic versioning:
   - MAJOR: Backward-incompatible principle removal or redefinition
   - MINOR: New principle or materially expanded section
   - PATCH: Clarifications, wording improvements, typo fixes
4. Communicate changes to all contributors
5. Update dependent templates and documentation within 1 week

**Compliance Review:**
- All PRs MUST pass automated compliance checks (linting, testing, coverage)
- Monthly architecture review to assess adherence to principles
- Violations require documented justification or remediation plan
- Technical debt introduced MUST be tracked in issues with remediation timeline

**Versioning Policy:**
- Public API follows semantic versioning strictly
- Breaking changes allowed only in MAJOR version bumps
- Deprecation warnings required one MINOR version before removal
- Migration guides MUST accompany breaking changes

**Version**: 1.0.0 | **Ratified**: 2025-12-11 | **Last Amended**: 2025-12-11
