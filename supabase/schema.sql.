-- Run this whole script in Supabase SQL Editor.
create extension if not exists pgcrypto;
create table if not exists public.profiles(id uuid primary key references auth.users(id) on delete cascade,username text unique not null check(username=lower(username) and username ~ '^[a-z0-9_]{3,24}$'),display_name text not null default '',created_at timestamptz default now());
alter table public.profiles enable row level security;
create or replace function public.yh_new_profile() returns trigger language plpgsql security definer set search_path=public as $$ declare u text; begin u:=lower(coalesce(new.raw_user_meta_data->>'username','')); if u !~ '^[a-z0-9_]{3,24}$' then u:='user_'||substr(replace(new.id::text,'-',''),1,12); end if; insert into public.profiles(id,username,display_name) values(new.id,u,coalesce(new.raw_user_meta_data->>'display_name',u)); return new; end $$;
drop trigger if exists yh_auth_profile on auth.users; create trigger yh_auth_profile after insert on auth.users for each row execute procedure public.yh_new_profile();
create table if not exists public.friendships(id uuid primary key default gen_random_uuid(),user_id uuid not null references profiles(id) on delete cascade,friend_id uuid not null references profiles(id) on delete cascade,status text not null default 'pending' check(status in('pending','accepted','declined')),created_at timestamptz default now(),check(user_id<>friend_id),unique(user_id,friend_id));
alter table public.friendships enable row level security;
create table if not exists public.messages(id uuid primary key default gen_random_uuid(),sender_id uuid not null references profiles(id) on delete cascade,recipient_id uuid not null references profiles(id) on delete cascade,conversation_key text not null,body text not null check(length(body) between 1 and 4000),created_at timestamptz default now(),check(sender_id<>recipient_id));
create index if not exists yh_msg_idx on public.messages(conversation_key,created_at);
alter table public.messages enable row level security;
drop policy if exists profile_read on public.profiles; create policy profile_read on public.profiles for select to authenticated using(true);
drop policy if exists profile_update on public.profiles; create policy profile_update on public.profiles for update to authenticated using(auth.uid()=id) with check(auth.uid()=id);
drop policy if exists friendship_read on public.friendships; create policy friendship_read on public.friendships for select to authenticated using(auth.uid()=user_id or auth.uid()=friend_id);
drop policy if exists friendship_insert on public.friendships; create policy friendship_insert on public.friendships for insert to authenticated with check(auth.uid()=user_id and status='pending');
drop policy if exists friendship_update on public.friendships; create policy friendship_update on public.friendships for update to authenticated using(auth.uid()=friend_id) with check(auth.uid()=friend_id and status in('accepted','declined'));
drop policy if exists message_read on public.messages; create policy message_read on public.messages for select to authenticated using(auth.uid()=sender_id or auth.uid()=recipient_id);
drop policy if exists message_insert on public.messages; create policy message_insert on public.messages for insert to authenticated with check(auth.uid()=sender_id and auth.uid()<>recipient_id);
do $$ begin alter publication supabase_realtime add table public.messages; exception when duplicate_object then null; when others then if sqlstate<>'42710' then raise; end if; end $$;
