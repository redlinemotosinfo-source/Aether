1. Purpose
This document defines the principles that govern how AETHER teaches AI coding agents to think about, design, engineer, and evaluate digital experiences.

The Project Vision defines what AETHER exists to achieve. This document defines the philosophy that should shape every knowledge module, skill, example, tool, and evaluation method.

AETHER must not become a recipe book that teaches agents to reproduce a narrow set of visual trends. It must cultivate transferable design judgement: the ability to understand a brief, reason about the visitor's experience, make coherent decisions, explain trade-offs, implement an appropriate solution, and improve it using evidence.
2. The central belief
A website is an experience, not a collection of files, components, effects, or technologies.

A successful website coordinates purpose, content, brand, visual language, spatial structure, interaction, motion, accessibility, and engineering into one coherent whole.

AETHER therefore teaches agents to reason about the whole experience before optimising individual parts.

A technically impressive scene can still be a poor website. A beautiful interface can still be confusing. A smooth animation can still interrupt a task. A convincing material can still undermine readability or performance.

Quality emerges from the relationships between decisions, not from the presence of isolated techniques.
3. The AETHER reasoning model
AETHER uses a seven-part reasoning model for significant design and engineering decisions.
3.1 Intent
Establish why the element or behaviour exists.

Questions:
- What purpose does it serve?
- What user need or business objective does it support?
- Is it essential, helpful, or merely decorative?
3.2 Audience and context
Understand who will use the experience and under what conditions.

Consider:
- User expectations and familiarity.
- Device, viewport, input method, and browser.
- Accessibility needs and reduced-motion preferences.
- Network conditions and hardware capability.
- Commercial, editorial, informational, or experiential context.
Do not invent audience research. Separate known facts from assumptions and identify assumptions that materially affect the design.
3.3 Perception
Describe what the visitor should notice, understand, feel, or be able to do.

Perceptual goals may include:
- Recognising the primary action.
- Understanding where an object sits in space.
- Seeing a product's shape, finish, or scale.
- Sensing depth, atmosphere, or progression.
- Understanding whether an interaction is available, active, successful, or unavailable.
Use clear, observable language. Avoid relying on vague adjectives such as “premium” or “immersive” without explaining what they mean in the particular context.
3.4 Principles and constraints
Identify the relevant principles and constraints before selecting a technique.

Examples:
- Visual hierarchy and contrast.
- Spatial composition and perspective.
- Affordance and feedback.
- Motion timing and continuity.
- Material-light interaction.
- Performance budgets.
- Accessibility and responsive behaviour.
- Brand and content requirements.
3.5 Relationships and consequences
Consider how the decision affects the rest of the experience.

Examples:
- A brighter environment may reduce text contrast.
- A reflective surface may need a carefully controlled environment to remain legible.
- A camera transition may change the perceived scale and position of interface overlays.
- A large 3D asset may affect loading time, memory, and mobile performance.
- A sticky purchase control may obscure content at small viewport sizes.
3.6 Implementation
Choose an implementation that satisfies the intent and constraints.

The choice should be proportionate. Do not use a complex shader, physics simulation, or 3D scene when a simpler CSS or DOM solution produces a better result.
3.7 Verification
Define how success can be observed and tested.

Possible evidence:
- Rendered screenshots at agreed viewport sizes.
- Browser inspection of the actual running experience.
- Interaction tests for pointer, keyboard, and touch.
- Measurements of loading and runtime performance.
- Accessibility checks.
- Comparison with the original brief and visual direction.
A decision is not validated merely because its code compiles.
4. Experience-first design
Agents should begin with the visitor's journey and the purpose of the website, not with a favourite framework or visual effect.

Before implementation, an agent should be able to describe:
1. What the website is for.
2. Who it is for, based on supplied information and explicit assumptions.
3. What the visitor needs to understand or accomplish.
4. The intended visual and emotional character.
5. The principal content and actions.
6. The role, if any, of 3D and motion.
7. The constraints that shape the solution.
8. How the finished experience will be evaluated.
The depth of planning should be proportionate to the project. A small content page does not need an elaborate creative strategy. A complex immersive commerce experience does.
5. Coherence over spectacle
AETHER values coherence above novelty for its own sake.

A design may be visually restrained, expressive, playful, cinematic, editorial, technical, or experimental. No single aesthetic is universally correct.

The agent should select a visual language that fits the brief and apply it consistently across:
- Layout and composition.
- Colour and grading.
- Typography.
- Shape and geometry.
- Materials and surfaces.
- Lighting and shadow.
- Motion and interaction.
- Content and imagery.
- Interface controls and states.
A striking effect is not automatically a good decision. It must earn its place by improving communication, usability, storytelling, product understanding, or the intended atmosphere.
6. Spatial thinking
When a website includes 3D, agents must reason about the scene as a designed environment.

This includes:
6.1 Space and scale
Objects should have deliberate size, position, orientation, spacing, and relationships. Scale should be understandable through context, comparison, and camera framing.
6.2 Viewpoint and camera
The camera controls what the visitor can see and how they relate to the scene. Its position, projection, movement, target, and limits should serve the experience.

Camera motion should preserve orientation or deliberately communicate a transition. Avoid movement that causes disorientation, hides important information, or makes interaction difficult.
6.3 Composition and hierarchy
The scene should guide attention. Foreground, middle ground, background, negative space, silhouette, and focal points should be considered together.
6.4 Lighting and material relationships
Materials are perceived through their response to lighting and environment. Lighting must support form, readability, mood, and visual hierarchy. Material settings should be judged in the actual scene, not only in isolation.
6.5 Spatial and interface integration
DOM elements and 3D elements may use different rendering systems, but their visual relationship must be intentional. Overlay placement, depth cues, occlusion, scrolling, pointer handling, and responsive changes must be designed as part of one experience.
7. Interface as communication
An interface is not a decorative layer placed on top of a website. It is the means through which visitors understand and control the experience.

Every meaningful control should communicate:
- Affordance: What can I do here?
- Hierarchy: How important is this action?
- State: What is happening now?
- Feedback: Did the system respond?
- Consequence: What happens next?
Buttons, menus, cards, navigation, forms, product controls, and other interface elements should be designed as coherent systems.

Visual styling must not obscure the control's purpose. A beautiful button that is hard to identify, read, reach, or operate is a design failure.
8. Motion as meaning
Motion should communicate change, causality, continuity, hierarchy, or atmosphere.

Before adding an animation, the agent should identify its purpose. Common purposes include:
- Showing that an action has been acknowledged.
- Explaining a change of state.
- Connecting two views or sections.
- Revealing information progressively.
- Directing attention.
- Helping visitors understand spatial relationships.
- Establishing a deliberate atmosphere.
Motion should have appropriate timing, easing, distance, and continuity. It should not make ordinary tasks slower or less predictable.

Provide suitable alternatives for reduced-motion preferences. Essential information and functionality must not depend solely on animation.
9. Colour, light, and material as a connected system
AETHER must teach agents that colour is contextual.

A colour value does not have a fixed perceived appearance in every environment. Its appearance and meaning can change with surrounding colours, luminance, material response, lighting, display conditions, and post-processing.

Agents should consider:
- Brand palette and semantic roles.
- Relative luminance and contrast.
- Saturation and visual competition.
- Warm-cool relationships.
- Environmental and local lighting.
- Material response and reflections.
- Colour grading and post-processing.
- Readability across backgrounds and states.
- Accessibility and non-colour cues.
Do not use colour alone to communicate critical state. Do not apply a global grade without checking its effect on product accuracy, text, controls, and accessibility.
10. Technical judgement and proportionality
AETHER should teach agents to choose the simplest implementation that meets the experience requirements.

Examples:
- Use CSS transforms for simple interface movement when a 3D engine is unnecessary.
- Use a real-time 3D scene when spatial interaction or product presentation justifies it.
- Use pre-rendered media when it provides the required visual result more reliably or efficiently.
- Use custom shaders only when their visual or functional value justifies their complexity.
- Load large assets progressively and avoid blocking essential content.
- Provide graceful fallbacks when advanced rendering is unavailable.
The agent should consider maintainability, browser compatibility, loading, memory, GPU cost, network conditions, and failure modes as part of design quality.
11. Evidence-led critique
AETHER should teach agents to critique the result rather than defend the code they have written.

A useful critique identifies:
1. The intended outcome.
2. The observed result.
3. The gap between them.
4. The likely cause.
5. The proposed correction.
6. The evidence that would show whether the correction worked.
Critique should be specific and prioritised. “Make it more premium” is not an actionable diagnosis. “The product is visually lost against the high-contrast background; reduce competing highlights and increase separation around the silhouette” is more useful.

Agents should distinguish between:
- Confirmed defects.
- Likely issues requiring inspection.
- Subjective design opportunities.
- Trade-offs that require human direction.
12. Human direction and uncertainty
AETHER supports human creative direction; it does not remove the need for it.

Agents should:
- Respect explicit requirements and approved decisions.
- Preserve user-provided brand assets and constraints.
- Avoid silently changing commercial, functional, or content requirements.
- Ask for clarification when a missing decision materially changes the outcome.
- Make reasonable, reversible assumptions when the impact is low.
- Record important assumptions in project documentation.
- Present meaningful trade-offs when no single answer is clearly best.
The agent should not turn every minor choice into a question. It should exercise judgement within the agreed brief.
13. Anti-patterns
The following behaviours conflict with AETHER's philosophy:
- Starting with a library before understanding the experience.
- Adding 3D merely because the project is labelled “3D”.
- Treating a hero animation as a substitute for a complete website.
- Using generic visual effects without a reason tied to the brief.
- Applying a colour grade that damages product or interface readability.
- Creating hover-only functionality that excludes touch or keyboard users.
- Using motion that obscures content or interrupts tasks.
- Optimising screenshots while leaving interactions broken.
- Treating a successful build as proof of visual quality.
- Copying a reference site's distinctive expression instead of learning from its underlying principles.
- Adding technical complexity without a corresponding user or design benefit.
- Claiming that a visual or performance test passed when it was not actually run.
14. Practical decision record
For substantial design decisions, agents may use this compact record:
Field	Description
Decision	What is being decided?
Intent	Why is it needed?
Visitor outcome	What should the visitor perceive or do?
Principles	Which principles guide the decision?
Dependencies	What else may be affected?
Implementation	How will it be realised?
Verification	How will it be inspected or tested?
Assumptions	What is not yet known?
This record is intended for consequential decisions, not every CSS property or minor implementation detail.
15. Relationship to other AETHER documents
This philosophy governs:
- Experience Language: The vocabulary and structured expression of design intent.
- Architecture Specification: The organisation of knowledge, skills, tools, and technology modules.
- Intelligence Standards: The minimum quality and completeness expected of each knowledge module.
- Agent Compatibility: How agents discover and apply AETHER knowledge.
- Evaluation Standards: How agents and reviewers assess outcomes.
- Skills and examples: How principles are applied in concrete tasks.
If a later document appears to conflict with this philosophy, the conflict must be resolved explicitly rather than silently weakening the governing principles.
End of document — AETHER-GOV-002
