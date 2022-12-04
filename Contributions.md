# Table of Content

- [Add Campus to the cluster map](#Add-Campus-to-the-cluster-map)

# Add Campus to the cluster map

Hi folks 👋 

You came here because you think your campus would be cool on S42 and you want to be part of the project? You've come to the right place. 
Here's how to get involved.

> 👀 I consider that you have already read and done what was said in  [CONTRIBUTIONG.md](https://github.com/42Atomys/stud42/blob/main/CONTRIBUTING.md)

So, you have the app in local or in codespace or in a galactic banana, and want to add the `galatic` campus.

1. Go to `web/ui/src/lib/clustersMap/types.d.ts` and add `galatic` to the types `CampusNames`
2. Create a new file `galatic.ts` on the folder `web/ui/src/lib/clustersMap/campus` and fill the class (see `campus/paris.ts` for an example)
3. Declare your new class in the file `web/ui/src/lib/clustersMap/index.ts` on the const `Campuses` following the alphabetic order.
4. It's done 🎉 

> Remember to start the linter to check your new file !