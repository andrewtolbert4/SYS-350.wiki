# Week 11 - CI/CD Local

## Repo cicd-enterprise
https://github.com/andrewtolbert4/sys350-cicd-enterprise/tree/cicd-enterprise
## Broken Config Run
https://github.com/andrewtolbert4/sys350-cicd-enterprise/actions/runs/42703382782
## Sabotage Run
https://github.com/andrewtolbert4/sys350-cicd-enterprise/actions/runs/42912271624
## Final Green Approval ( Ran into some issues with some things but wanted to submit this. I think my issue was not having github pro. )
https://github.com/andrewtolbert4/sys350-cicd-enterprise/actions/runs/42924487217
## Sabotage Reflection

### Prediction:
My prediction is that adding 'stop_grace_period = 120' to docker_container.windows will be caught at the validate stage because docker_container does not accept stop_grace_period as an argument so it will flag it as unsupported.

### Reflection Post
After comparing my prediction to what ended up happening I was correct with what I thought would happen. I had predicted that adding the 'stop_grace_period = 120' would cause an error at the validate stage and that is exactly what happened.
<img width="877" height="248" alt="Screenshot 2026-11-10 at 6 55 40 PM" src="https://github.com/user-attachments/assets/cd7529bd-6d66-4efa-bf8c-dca87a45bb84" />
