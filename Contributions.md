# Table of Content

- [Add Campus to the cluster map](#add-campus-to-the-cluster-map)

# Add Campus to the cluster map

## Code Contribution

Hi folks 👋 

You came here because you think your campus would be cool on S42 and you want to be part of the project? You've come to the right place. 
Here's how to get involved.

> 👀 I consider that you have already read and done what was said in  [CONTRIBUTIONG.md](https://github.com/42Atomys/stud42/blob/main/CONTRIBUTING.md)

So, you have the app in local or in codespace or in a galactic banana, and want to add the `galatic` campus.

1. Go to `web/ui/src/lib/clustersMap/types.d.ts` and add `galatic` to the types `CampusNames`
2. Create a new file `galatic.ts` on the folder `web/ui/src/lib/clustersMap/campus` and fill the class (see `campus/paris.ts` for an example)
3. Declare your new class in the file `web/ui/src/lib/clustersMap/index.ts` on the const `Campuses` following the alphabetic order.
4. It's done 🎉 


📚ℹ For the cluster text, you can find all entities types in the file `web/ui/src/lib/clustersMap/types.d.ts`

- `P` is used to create a pillar on the cluster
- `T:` is the prefix to create a Text component (example `T:r1` to dispaly `r1`)
- `W:` is the prefix to create a Workspace component following by the full identifier of the host (example `W:e1r1p1` for the host `e1r1p1`)
- `null` is used to create an empty space

> Remember to start the linter to check your new file !

## 42 Campus Staff Approbation 

Any new campus map MUST BE validated by the campus staff. Don't worry, @42atomys will handle the validation process. Keep in mind that this is a process which will take a few days or weeks to be approved by the campus. 

If you are a staff member, please send an email to [contact@s42.app](mailto:contact@s42.app) to approve or decline your campus integration before a PR is created or when a PR is opened. I will contact you automatically when a PR is opened for your campus.

> Process of each campus can be found on the [S42 - Campus integration Project](https://github.com/users/42atomys/projects/6)
