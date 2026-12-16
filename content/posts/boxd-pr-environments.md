---
title: "Fast and Cheap PR environments on boxd.sh"
date: 2026-12-16
slug: "boxd-pr-environments"
tags: ["devops", "microvms"]
---

Since writing code is no longer a bottleneck, verification is now more important than ever. It's common for devs to have multiple agents running in parallel working in different git workdirs on different stuff.

However, running things locally and verifing means different agents will conflict against each other and also you may have a time-consuming setup method and you may need to seed/reset the environment after testing a PR.

I have tried to build PR environments on top of k8s and ArgoCD, but tbh it was a huge pain. Since the environments were running at all times you had to waste a lot of resources. And for dependencies (like PostgreSQL) you either shared one server among all preview environments (which caused lots of issues for me) or you have to pay the resource overhead for the isolation.

But sandbox clouds offer an alternatie: what if machines were forkable, disposable, and you could put them to sleep and not pay for them and they'd wake up <1s when they get traffic.

This is an excellent foundation for PR environments because these environments may live for the lifetime of the PR (anywhere between a few minutes or a few weeks) but only are used for a couple hours at most. They spend most of their life idle. So it's great to have them hibernate after X minutes of idleness.

I now have built this on top of boxd.sh for my day-time job and also for message24. It's a huge capability unlock because boxd.sh machines are microvms that boot linux. So you can run docker, docker compose, linux programs, configure networking, etc... which means you can configure the environment however you want: dependencies (PostgreSQL, RabbitMQ, S3, ...) and mock external dependencies at the network level (trap packets and redirect to a mock impl. Example: Emails)

I really enjoy how robust and simple the whole thing is, and how truely little it costs me.

<div style="position: relative; padding-bottom: 56.25%; height: 0;"><iframe src="https://cap.so/embed/2m64kvpqz9mc68v?title=false&owner=false&branding=false" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"></iframe></div>
