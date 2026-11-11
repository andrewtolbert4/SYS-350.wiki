# Week 11 - CI/CD Local

## Repo cicd-enterprise
https://github.com/andrewtolbert4/sys350-cicd-enterprise/tree/cicd-enterprise
<img width="927" height="572" alt="Screenshot 2026-11-10 at 7 01 29 PM" src="https://github.com/user-attachments/assets/e7922ae4-4bc9-4c0c-8716-e9423c392e05" />

## Broken Config Run
https://github.com/andrewtolbert4/sys350-cicd-enterprise/actions/runs/42703382782
<img width="908" height="827" alt="Screenshot 2026-11-10 at 7 01 53 PM" src="https://github.com/user-attachments/assets/ada9e3d2-6f36-4e03-a4d1-73ec047e0730" />
<img width="929" height="429" alt="Screenshot 2026-11-10 at 7 02 09 PM" src="https://github.com/user-attachments/assets/ce6925d2-55f0-4e7d-83d8-a9a6bd2dda66" />

## Sabotage Run
https://github.com/andrewtolbert4/sys350-cicd-enterprise/actions/runs/42912271624
<img width="934" height="311" alt="Screenshot 2026-11-10 at 7 02 30 PM" src="https://github.com/user-attachments/assets/f23bff1a-17d4-40aa-9cca-b0d5c3a51641" />
<img width="923" height="612" alt="Screenshot 2026-11-10 at 7 02 49 PM" src="https://github.com/user-attachments/assets/aa6c21ec-d01e-4c57-bb04-136396b08d38" />

## Final Green Approval ( Ran into some issues with some things but wanted to submit this. I think my issue was not having github pro. )
https://github.com/andrewtolbert4/sys350-cicd-enterprise/actions/runs/42924487217
<img width="942" height="347" alt="Screenshot 2026-11-10 at 7 03 04 PM" src="https://github.com/user-attachments/assets/9240807e-066a-43d2-992f-ad19f43a0bfc" />
<img width="886" height="241" alt="Screenshot 2026-11-10 at 7 03 36 PM" src="https://github.com/user-attachments/assets/223c045d-7a8b-489d-8bcf-0c2e8c4c476f" />

## Sabotage Reflection

### Prediction:
My prediction is that adding 'stop_grace_period = 120' to docker_container.windows will be caught at the validate stage because docker_container does not accept stop_grace_period as an argument so it will flag it as unsupported.

### Reflection Post
After comparing my prediction to what ended up happening I was correct with what I thought would happen. I had predicted that adding the 'stop_grace_period = 120' would cause an error at the validate stage and that is exactly what happened.
<img width="877" height="248" alt="Screenshot 2026-11-10 at 6 55 40 PM" src="https://github.com/user-attachments/assets/cd7529bd-6d66-4efa-bf8c-dca87a45bb84" />
